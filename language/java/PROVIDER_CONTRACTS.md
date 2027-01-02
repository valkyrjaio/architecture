# Valkyrja Provider Contracts — Java

## Overview

The Java provider contracts take this shape:

- No annotations needed on `ComponentProviderContract` methods. The build tool reads the return value of each method from
  the AST
- `new X()` used in list literals — `ObjectCreationExpr` nodes carry the class name directly; no reflection needed
- `List.of(...)` for immutable list returns
- `Map.of(...)` for immutable map returns
- All Valkyrja exceptions extend `RuntimeException` (unchecked)
- Publisher methods are static. The build tool reads each `ClassName::methodName` reference and writes that reference into
  the generated class
- Instance methods throughout — the framework instantiates providers and calls methods directly

### Java Works Without Cache

Provider methods return instances directly. The framework traverses the provider tree by direct method calls, with no
string lookup and no registry. Only an annotated controller or listener class needs reflection, because a collector
reads its annotations. The HTTP application collects HTTP route providers only from the
component providers that implement `io.valkyrja.http.application.provider.contract.ComponentProviderContract`:

```java
// framework bootstrap — direct method calls, no cache needed
for (ComponentProviderContract component : componentProviders) {
    for (ServiceProviderContract provider : component.getContainerProviders(app)) {
        providers.register(provider); // records the publishers, and runs none of them ✅
    }
    if (!(component instanceof io.valkyrja.http.application.provider.contract.ComponentProviderContract httpComponent)) {
        continue; // the component serves no HTTP routes
    }
    for (HttpRouteProviderContract provider : httpComponent.getHttpProviders(app)) {
        controllers.addAll(provider.getControllerClasses()); // the collector reads the annotations
        for (RouteContract route : provider.getRoutes()) { // direct call ✅
            collection.add(processor.route(route));
        }
    }
}
```

`componentProviders` holds the whole tree, because the framework adds the providers that each `getComponentProviders`
names first.

Cache is a cold-start optimization for environments where startup time is critical.

---

## ComponentProviderContract

The aggregator of a component or of a subcomponent. Returns lists of sub-provider **instances** by category. Build
tool reads return values directly from AST — must be simple `List.of()` literals with no conditional logic. Each list
element must be a `new X()` expression — Sindri reads `ObjectCreationExpr.type` to extract the provider class name.

```java
// package: io.valkyrja.application.provider.contract
package io.valkyrja.application.provider.contract;

import io.valkyrja.application.kernel.contract.ApplicationContract;
import io.valkyrja.container.provider.contract.ServiceProviderContract;
import io.valkyrja.event.provider.contract.ListenerProviderContract;

import java.util.List;

public interface ComponentProviderContract {

    /**
     * Get the component providers this component depends on.
     * The framework ensures all listed components are fully registered
     * before this component's providers are registered.
     * Must return a simple List.of() literal — no conditional logic.
     * Each element must be a new X() expression.
     */
    List<ComponentProviderContract> getComponentProviders(ApplicationContract app);

    /**
     * Get the component's container service providers.
     * Must return a simple List.of() literal — no conditional logic.
     */
    List<ServiceProviderContract> getContainerProviders(ApplicationContract app);

    /**
     * Get the component's event listener providers.
     * Must return a simple List.of() literal — no conditional logic.
     */
    List<ListenerProviderContract> getEventProviders(ApplicationContract app);
}
```

Each protocol has its own contract in its `application.provider.contract` package, under the same name. The protocol
contract extends the shared `ComponentProviderContract`, which it names by its fully qualified name, and adds one
getter. The Cli, Grpc and Queue contracts have the same shape as the HTTP contract:

```java
// package: io.valkyrja.http.application.provider.contract
package io.valkyrja.http.application.provider.contract;

import io.valkyrja.application.kernel.contract.ApplicationContract;
import io.valkyrja.http.routing.provider.contract.HttpRouteProviderContract;

import java.util.List;

public interface ComponentProviderContract
        extends io.valkyrja.application.provider.contract.ComponentProviderContract {

    /**
     * Get the component's HTTP route providers.
     * Must return a simple List.of() literal — no conditional logic.
     */
    List<HttpRouteProviderContract> getHttpProviders(ApplicationContract app);
}
```

A component implements only the protocol contracts for which it returns routes. A component with no routes implements
`ComponentProviderContract` alone.

### AppHttpComponentProvider Implementation

An application names `HttpApplicationComponentProvider` first. That provider of the framework aggregates the components
that an HTTP application needs.

```java
package app.http.provider;

import io.valkyrja.application.kernel.contract.ApplicationContract;
import io.valkyrja.application.provider.contract.ComponentProviderContract;
import io.valkyrja.container.provider.contract.ServiceProviderContract;
import io.valkyrja.event.provider.contract.ListenerProviderContract;
import io.valkyrja.http.application.provider.HttpApplicationComponentProvider;
import io.valkyrja.http.routing.provider.contract.HttpRouteProviderContract;

import java.util.List;

public class AppHttpComponentProvider
        implements io.valkyrja.http.application.provider.contract.ComponentProviderContract {

    @Override
    public List<ComponentProviderContract> getComponentProviders(ApplicationContract app) {
        return List.of(
                new HttpApplicationComponentProvider() // the components of an HTTP application
        );
    }

    @Override
    public List<ServiceProviderContract> getContainerProviders(ApplicationContract app) {
        return List.of(
                new UserServiceProvider()
        );
    }

    @Override
    public List<ListenerProviderContract> getEventProviders(ApplicationContract app) {
        return List.of(
                new UserListenerProvider()
        );
    }

    @Override
    public List<HttpRouteProviderContract> getHttpProviders(ApplicationContract app) {
        return List.of(
                new UserHttpRouteProvider()
        );
    }
}
```

---

## ServiceProviderContract

Container bindings provider. `publishers()` returns a map of class token to publisher method reference. The build tool
reads the map from the AST, and resolves each method reference to its class. It writes the reference into
`AppContainerData`. It does not read the method body. A publisher needs no annotation, because the map is the
declaration.

```java
package io.valkyrja.container.provider.contract;

import io.valkyrja.container.manager.contract.ContainerContract;

import java.util.Map;
import java.util.function.Consumer;

public interface ServiceProviderContract {

    /**
     * Any custom publishers for services provided by this provider.
     *
     * The map must be a simple Map.of() literal — no conditional logic.
     * Use Map.ofEntries() with Map.entry() for more than ten bindings.
     * Each value must be a static method reference on the same class.
     * The build tool reads the map from the AST, and writes each method
     * reference into the generated class.
     *
     * No annotation is needed on publisher methods.
     *
     * Example:
     *   Map.of(
     *       UserRepositoryContract.class, UserServiceProvider::publishUserRepository
     *   )
     *
     *   public static void publishUserRepository(ContainerContract container) {
     *       container.setSingleton(
     *           UserRepositoryContract.class,
     *           new UserRepository(container.getSingleton(DatabaseContract.class))
     *       );
     *   }
     */
    Map<Class<?>, Consumer<ContainerContract>> publishers();
}
```

### UserServiceProvider Implementation

```java
package app.http.provider;

import io.valkyrja.container.manager.contract.ContainerContract;
import io.valkyrja.container.provider.contract.ServiceProviderContract;
import app.repository.UserRepository;
import app.repository.contract.UserRepositoryContract;
import app.service.contract.DatabaseContract;

import java.util.Map;
import java.util.function.Consumer;

public class UserServiceProvider implements ServiceProviderContract {

    /**
     * Build tool reads this map from the AST, and writes each method
     * reference into the generated class.
     */
    @Override
    public Map<Class<?>, Consumer<ContainerContract>> publishers() {
        return Map.of(
                UserRepositoryContract.class, UserServiceProvider::publishUserRepository
        );
    }

    /**
     * The generated class calls this method by reference.
     * No annotation is needed, because the publishers() map names the method.
     */
    public static void publishUserRepository(ContainerContract container) {
        container.setSingleton(
                UserRepositoryContract.class,
                new UserRepository(container.getSingleton(DatabaseContract.class))
        );
    }
}
```

---

## HttpRouteProviderContract

HTTP route provider. The sources of routes: annotated controller classes (scanned for `@Route` and `@DynamicRoute`) and
explicit route object definitions. Routes are data structures. They carry the path, the name, the request methods, the
middleware, and the handler together. They cannot be expressed as a publisher-style map.

```java
package io.valkyrja.http.routing.provider.contract;

import io.valkyrja.http.routing.data.contract.RouteContract;

import java.util.List;

public interface HttpRouteProviderContract {

    /**
     * Get a list of attributed controller or action classes.
     * Build tool scans each class for @Route and @DynamicRoute.
     * @Handler names the handler of that route.
     * Returns empty list if using explicit routes only.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<Class<?>> getControllerClasses();

    /**
     * Get a list of explicit route definitions.
     * Routes are complete data structures. They carry path, name,
     * request methods, middleware, and handler together.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<RouteContract> getRoutes();
}
```

### UserHttpRouteProvider Implementation

```java
package app.http.provider;

import io.valkyrja.container.manager.contract.ContainerContract;
import io.valkyrja.http.message.response.contract.ResponseContract;
import io.valkyrja.http.routing.data.Route;
import io.valkyrja.http.routing.data.contract.RouteContract;
import io.valkyrja.http.routing.provider.contract.HttpRouteProviderContract;
import app.http.controller.UserController;
import app.http.controller.OrderController;

import java.util.List;

public class UserHttpRouteProvider implements HttpRouteProviderContract {

    @Override
    public List<Class<?>> getControllerClasses() {
        return List.of(
                UserController.class,
                OrderController.class
        );
    }

    /**
     * Handler is a method reference on this same class.
     * Sindri writes the reference into the generated class.
     */
    @Override
    public List<RouteContract> getRoutes() {
        return List.of(
                new Route("/orders", "orders.index", UserHttpRouteProvider::indexOrders)
        );
    }

    /** Handler method lives on the same class as the route that names it. */
    public static ResponseContract indexOrders(ContainerContract c, RouteContract route) {
        return c.getSingleton(OrderController.class).index(route);
    }
}
```

---

## Annotated Controller — Java

`@Handler` lives on the **implementation method**, and it names the handler by its class and its method name. An
annotation element takes a constant only, so it cannot hold a method reference. The handler is a static method. It may
live on the controller, the route provider, or any other class.

**Handler on the same controller:**

```java
package app.http.controller;

import io.valkyrja.container.manager.contract.ContainerContract;
import io.valkyrja.http.message.enum_.RequestMethod;
import io.valkyrja.http.message.response.contract.ResponseContract;
import io.valkyrja.http.routing.attribute.Parameter;
import io.valkyrja.http.routing.attribute.Route;
import io.valkyrja.http.routing.attribute.route.Handler;
import io.valkyrja.http.routing.data.contract.RouteContract;

public class UserController {

    // Annotations on the implementation method.
    // @Handler carries (class, method), and names the handler wherever it lives.
    @Route(path = "/users/{id}", name = "users.show", requestMethods = {RequestMethod.GET})
    @Parameter(name = "id", regex = "[0-9]+")
    @Handler(handlerClass = UserController.class, handlerMethod = "showHandler")
    public ResponseContract show(RouteContract route) {
        return userService.findById(route).toResponse();
    }

    @Route(path = "/users", name = "users.store", requestMethods = {RequestMethod.POST})
    @Handler(handlerClass = UserController.class, handlerMethod = "storeHandler")
    public ResponseContract store(RouteContract route) {
        // actual implementation
    }

    // Sindri resolves handlerClass and handlerMethod,
    // and writes UserController::showHandler into the generated class
    public static ResponseContract showHandler(ContainerContract c, RouteContract route) {
        return c.getSingleton(UserController.class).show(route);
    }

    public static ResponseContract storeHandler(ContainerContract c, RouteContract route) {
        return c.getSingleton(UserController.class).store(route);
    }
}
```

**Handler on the route provider:**

```java
public class UserController {

    // @Handler points to the route provider
    @Route(path = "/users/{id}", name = "users.show", requestMethods = {RequestMethod.GET})
    @Parameter(name = "id", regex = "[0-9]+")
    @Handler(handlerClass = UserHttpRouteProvider.class, handlerMethod = "showUser")
    public ResponseContract show(RouteContract route) {
        // actual implementation
    }
}

public class UserHttpRouteProvider implements HttpRouteProviderContract {

    // Sindri writes UserHttpRouteProvider::showUser into the generated class
    public static ResponseContract showUser(ContainerContract c, RouteContract route) {
        return c.getSingleton(UserController.class).show(route);
    }
}
```

---

## CliRouteProviderContract

```java
package io.valkyrja.cli.routing.provider.contract;

import io.valkyrja.cli.routing.data.contract.RouteContract;

import java.util.List;

public interface CliRouteProviderContract {

    /**
     * Get a list of attributed controller or action classes.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<Class<?>> getControllerClasses();

    /**
     * Get a list of explicit CLI route definitions.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<RouteContract> getRoutes();
}
```

---

## ListenerProviderContract

```java
package io.valkyrja.event.provider.contract;

import io.valkyrja.event.data.contract.ListenerContract;

import java.util.List;

public interface ListenerProviderContract {

    /**
     * Get a list of attributed listener classes.
     * Build tool scans each class for the listener annotation.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<Class<?>> getListenerClasses();

    /**
     * Get a list of explicit listener definitions.
     * Listeners are complete data structures. They carry the event id,
     * a name, and the handler together.
     * Must be a simple List.of() literal — no conditional logic.
     */
    List<ListenerContract> getListeners();
}
```

---

## Build Tool Contract

Any method the build tool reads must return a single flat literal with no logic:

```
✅ return List.of(new HttpServerServiceProvider(), new HttpMiddlewareServiceProvider());
✅ return List.of(UserController.class, OrderController.class);
✅ return Map.of(UserRepositoryContract.class, UserServiceProvider::publishUserRepository);
✅ return Map.ofEntries(Map.entry(UserRepositoryContract.class, UserServiceProvider::publishUserRepository));
✅ return List.of(new Route("/users", "users.index", UserHttpRouteProvider::indexUsers));

❌ if (condition) { return List.of(...); }
❌ return List.of(getExtra());
❌ return List.of(RouteFactory.create("/users")); // a static factory call
❌ var list = new ArrayList<>(); list.add(...); return list;
```

---

## Handler Method Pointer Convention

A handler is a **static method**, and a declaration names it:

- A route in `getRoutes()` and a listener in `getListeners()` name a method on the **same provider class**. This is the same
  pattern that `publishers()` uses in a service provider.
- A route on an annotated controller names a method on **any class** through `@Handler`.

**Why:** The build tool carries a handler into the generated class as a method reference. It cannot carry the body of a
lambda. To copy a body, the tool would have to collect the imports of every file that holds a handler. Two files can
import different classes under one simple name, so the tool would also have to detect and resolve each conflict. A
method reference needs only the name of its class.

A provider keeps its handlers on its own class, so a reader finds the route and its handler in one file.

```
✅ Method reference on the same provider class
✅ @Handler that names a static method on any class

❌ Inline closures or lambdas in route/listener definitions
❌ An instance method as the handler
```

---

## Design Note — Why Routes Cannot Use a Publisher-Style Map

An early consideration was expressing routes the same way as container bindings: a map of route key to handler method
reference. This was rejected because routes are multi-dimensional data structures, not simple key→publisher pairs.

A route carries its path, its name, its request methods, one middleware list for each stage, and the request and
response structs. A dynamic route adds its parameters and its regex. All of them are in addition to the handler. The
constructor call `new Route("/orders", "orders.index", UserHttpRouteProvider::indexOrders)` populates all of these
fields together. Decomposing a route into a key and a handler would lose the metadata that the router needs to match a
path and to compile the route regexes.

The same reasoning applies to listeners. They carry the event id and a name alongside the handler. A map from the event
id to a handler has no place for the name, and it holds only one listener for each event.

Container bindings by contrast are simple key→publisher pairs. The binding key IS the complete identity. This is why
`publishers()` works as a map but `getRoutes()` must return complete route objects.
