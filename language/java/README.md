# Java Port — Implementation Notes

> Reference docs, in `convention/`: `THROWABLES.md`, `CONTAINER_BINDINGS.md`,
> `HANDLERS.md`, `DATA_CACHE.md`, `projects/sindri`, `CONTRACTS.md`
> Port order: the dependency tiers in `convention/PORT_PARITY.md`

## Documents

| Document                                         | Holds                                                                       |
| ------------------------------------------------ | --------------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md)               | the layout, the method names, the overridable steps and the segments        |
| [`TESTING.md`](TESTING.md)                       | the test tree, the names, the doubles and the coverage                      |
| [`CI_TOOLS.md`](CI_TOOLS.md)                     | the tools, the reason for each one, the settings and the gate               |
| [`RELEASING.md`](RELEASING.md)                   | the sources jar, the Gradle plugin id, and where the build states each name |
| [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) | the provider contracts, with full examples                                  |
| [`AGENTS.md`](AGENTS.md)                         | the summary that a coding agent reads                                       |

---

## Key Language Decisions

- **Package namespace:** `io.valkyrja`
- **Build tool:** Gradle
- **Records** for the registration data and the configs. A route, a parameter and a
  listener are open classes, because an application can extend them
- **`BiFunction<ContainerContract, Map<String, Object>, T>`** factories for bindings, and
  **`Consumer<ContainerContract>`** method references for the publishers
- **JavaParser** reads the source, and `sindri` writes each cache data class as text
- **Java's built-in `HttpServer`** as zero-dependency default, in the entry `App`
- **Build toolchain:** [`CI_TOOLS.md`](CI_TOOLS.md)
- **Project Loom virtual threads** for concurrency, so a blocking call needs no async code
- **The JVM process stays running**, so the port needs no runtime such as FrankenPHP to keep the application in memory
- **A cold start of the JVM is slow**, so the cache data files matter most in a
  serverless application
- All Valkyrja exceptions extend `RuntimeException` (unchecked), so a method declares
  no `throws` for them

---

## 1. Throwables

**Reference:** `THROWABLES.md`

### Hierarchy

```
ThrowableContract (interface · the root)
└── ComponentThrowable (interface · always present)

java.lang.RuntimeException
└── ValkyrjaRuntimeException (abstract · implements ThrowableContract)
    └── ComponentRuntimeException (abstract · always present · implements ComponentThrowable)
        └── ComponentSpecificException (concrete)

java.lang.IllegalArgumentException   ← Java has no InvalidArgumentException
└── ValkyrjaInvalidArgumentException (abstract · implements ThrowableContract)  ← parity name
    └── ComponentInvalidArgumentException (abstract · always present · implements ComponentThrowable)
        └── ComponentSpecificInvalidArgumentException (concrete)
```

Each base declares the method of the root:

```java
public abstract class ValkyrjaInvalidArgumentException
        extends IllegalArgumentException
        implements ThrowableContract {
    @Override
    public String getTraceCode() {
        return ThrowableFactory.getTraceCode(this);
    }
}
```

### Rules

- `ValkyrjaInvalidArgumentException` extends
  `java.lang.IllegalArgumentException` for language-level catchability while
  preserving cross-port naming parity
- The root is an interface. `java.lang.Throwable` is a class, so an interface cannot
  extend it, and a root class would take the one parent that each base needs for its
  native root
- Every exception carries the root, the bases included
- All base and categorical exceptions are `abstract`, so the compiler rejects `new` on
  them. Only a concrete exception is thrown
- Every component ships `ComponentRuntimeException` and
  `ComponentInvalidArgumentException` even if unused
- Shared subcomponents: `HttpRoutingRuntimeException`,
  `CliRoutingRuntimeException` etc.
- Unique subcomponents: `UploadedFileRuntimeException` etc. A name that reads as a
  component of its own takes the prefix even so, so the Request subcomponent gives
  `HttpRequestRuntimeException`
- The suffix is `*Exception`, because Java and its major frameworks, such as Spring, use it
- One file cannot import two exceptions with the same simple name. The
  `ComponentName*` prefix prevents that

### Catch the root

A `catch` clause accepts a subtype of `java.lang.Throwable` only, so the compiler
rejects `catch (ThrowableContract e)`. Catch `RuntimeException`, which every Valkyrja
exception extends, and test for the root:

```java
try {
    notifier.send(message);
} catch (RuntimeException exception) {
    if (!(exception instanceof ThrowableContract)) {
        throw exception; // not a Valkyrja exception
    }

    logger.error("The notification failed.", Map.of());
}
```

---

## 2. Container Bindings

**Reference:** `CONTAINER_BINDINGS.md`

### Class references

`.class` tokens are used as binding keys — compiler verified. A language that
names a class natively needs no constants file, so Java ships none: the token is
already the key, and the compiler already checks it. See
[`CONTAINER_BINDINGS.md`](../../convention/CONTAINER_BINDINGS.md) for the ports
that do need one, and why.

### Closure-based bindings

All bindings use lambda factories, and no binding uses reflection to construct a
service. A factory receives the container and the arguments of the caller:

```java
container.bind(
    RouterContract.class,
    (c, arguments) -> new Router(c.getSingleton(MatcherContract.class))
);

container.bindSingleton(
    RouterContract.class,
    (c, arguments) -> new Router(c.getSingleton(MatcherContract.class))
);
```

---

## 3. Provider Contracts

**Reference:** `PROVIDER_CONTRACTS.md`, and `DATA_CACHE.md` in `convention/`

### ComponentProviderContract

```java
public interface ComponentProviderContract {
    List<ComponentProviderContract> getComponentProviders(ApplicationContract app);

    List<ServiceProviderContract> getContainerProviders(ApplicationContract app);

    List<ListenerProviderContract> getEventProviders(ApplicationContract app);
}

// package io.valkyrja.http.application.provider.contract
public interface ComponentProviderContract
        extends io.valkyrja.application.provider.contract.ComponentProviderContract {
    List<HttpRouteProviderContract> getHttpProviders(ApplicationContract app);
}
```

The `ComponentProviderContract` in the `application.provider.contract` package of
Cli, Grpc and Queue has the same shape, and each adds the getter for its
protocol. The fully qualified name tells the shared contract apart. A component implements only the protocol contracts for which
it returns routes.

### The protocol application

The application contract of a protocol is an interface that extends the shared
`ApplicationContract`. The class extends the shared class in the `abstract_`
segment, and the class implements the protocol contract. An abstract class holds the
fields of the shared logic, and a Java interface holds no instance field.

The application finds the components of its protocol with the pattern form of
`instanceof`. A Java class implements an interface only when the class, or a parent,
names that interface. The pattern gives the value its protocol type without a cast.
Java has no import alias, so the fully qualified name tells two classes of the same
name apart.

### ServiceProviderContract

```java
public interface ServiceProviderContract {
    Map<Class<?>, Consumer<ContainerContract>> publishers();
}
```

`publishers()` returns a map of `.class` token to static method reference. A
publisher carries no annotation, because the map is the declaration. The build tool
reads the map, and writes each method reference into `AppContainerData`. It does not
read the body of a publisher.

### HttpRouteProviderContract / CliRouteProviderContract

```java
public interface HttpRouteProviderContract {
    List<Class<?>> getControllerClasses();

    List<RouteContract> getRoutes();
}
```

### ListenerProviderContract

```java
public interface ListenerProviderContract {
    List<Class<?>> getListenerClasses();

    List<ListenerContract> getListeners();
}
```

All provider list methods must return simple `List.of()` literals — no
conditional logic.

---

## 4. Handler Signatures

**Reference:** `HANDLERS.md`

### The handler types

A route handler takes the container and the **route**. Only a listener takes a map,
because a listener has no route. See
[`HANDLERS.md`](../../convention/HANDLERS.md).

```java
// HTTP route
BiFunction<ContainerContract, RouteContract, ResponseContract>

// CLI route
BiFunction<ContainerContract, RouteContract, OutputContract>

// gRPC route
BiFunction<ContainerContract, RouteContract, ServiceResponseContract>

// Queue route
BiFunction<ContainerContract, RouteContract, JobResult>

// Event listener
BiFunction<ContainerContract, Map<String, Object>, Object>
```

### The handler lives on the route contract

There is no handler contract per concern. The route contract declares
`getHandler()` and `withHandler()`, and `withHandler` returns a copy rather than
modifying the route, per
[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md).

### @Handler annotation on controller methods

```java
@Route(path = "/users/{id}", name = "users.show", requestMethods = {RequestMethod.GET})
@Parameter(name = "id", regex = "[0-9]+")
@Handler(handlerClass = UserController.class, handlerMethod = "showHandler")
public ResponseContract show(RouteContract route) {
    // the work of the action
}

public static ResponseContract showHandler(ContainerContract c, RouteContract route) {
    return c.getSingleton(UserController.class).show(route);
}
```

`@Route` declares the route. `@Handler` names the static method that the router calls.

The **route is a parameter**, and it is also set on the container before the
handler runs. The handler reads the route from its argument. Later code that does not
receive the route as an argument takes it from the container, under
`RouteContract.class`. A handler takes `ServerRequestContract` from the container only,
because the request is never a handler parameter.

Warning: a stage can run without a matched route, such as `ThrowableCaught` after an
early failure. The container then holds no route, and it throws. Call `has(RouteContract.class)` first.

---

## 5. Records for Data Classes

The style of a record depends on its context:

### Framework records — Option A (components + compact constructor)

Framework registration-data records carry runtime state and may be instantiated with varying
values. Each record component takes the name of the interface method it
satisfies, so the compiler generates the accessor. A compact constructor copies
each collection, so a caller cannot mutate the record through the reference it
passed in. A no-arg constructor delegates to the canonical constructor and
defaults every component to an empty collection.

```java
public record NotifierData(
        Map<String, Supplier<ChannelContract>> channels,
        Map<String, String> defaults)
        implements NotifierDataContract {

    public NotifierData {
        channels = Map.copyOf(channels);
        defaults = Map.copyOf(defaults);
    }

    public NotifierData() {
        this(Map.of(), Map.of());
    }
}
```

### Generated/app records — Option B (no components, explicit overrides)

App-level data records (generated by Sindri) declare static, compile-time-known
data. They carry no state — data lives in the method bodies. This maps directly
to what Sindri generates: method bodies returning populated literal maps.

```java
public record AppHttpRoutingData() implements HttpRoutingDataContract {

    @Override
    public Map<String, Supplier<RouteContract>> routes() {
        return Map.of(
                "home",  () -> new Route("/", "home", HttpRouteProvider::homeHandler),
                "about", () -> new Route("/about", "about", HttpRouteProvider::aboutHandler)
        );
    }

    @Override
    public Map<String, Map<String, String>> paths() {
        return Map.of(
                "HEAD", Map.of("/", "home", "/about", "about"),
                "GET", Map.of("/", "home", "/about", "about")
        );
    }

    @Override
    public Map<String, Map<String, String>> dynamicPaths() {
        return Map.of();
    }

    @Override
    public Map<String, Map<String, String>> regexes() {
        return Map.of();
    }
}
```

The name of the route keys `routes()`, and each value constructs its route on demand.
`paths()`, `dynamicPaths()` and `regexes()` map a request method to its paths, and each
path to the name of a route.

The starter app versions of these files use `Map.of()` for all methods. Sindri writes
each file again with populated maps during cache generation.

---

## 6. Sindri — Cache Generation

**Reference:** `projects/sindri`

`sindri` is a Valkyrja Cli application. Its command `generate` takes one argument, the
path of the application config class.

### Setup

Give `sindri` and the sources jar of the framework a configuration of their own, and
run the command as a task:

```kotlin
val sindri by configurations.creating

dependencies {
    sindri("io.valkyrja:sindri:$sindriVersion")
    sindri("io.valkyrja:valkyrja:$valkyrjaVersion:sources")
}

tasks.register<JavaExec>("sindriHttp") {
    classpath = sindri
    mainClass.set("io.sindri.Sindri")
    args("generate", "src/main/java/app/http/Config.java")
}
```

The starter application has one task for each config, and the task `sindri` runs all of
them.

### The config class is the entry point

There is no configuration file. `sindri` reads the application config class to discover
the full provider tree, then walks the source file of each provider.

### Declaration extraction via JavaParser

JavaParser parses each file into a syntax tree. `sindri` resolves each class name from
the import list of the file. So import each class by its own name in a config and in a
provider, because a wildcard import does not say which package holds a class. What is
read is a named method reference, never a lambda body
([`HANDLERS.md`](../../convention/HANDLERS.md)).

`sindri` finds the source of a framework provider in the `-sources.jar` on its
classpath. The compiled jar holds no source. The framework itself never reads source, with
or without the cache.

### Code generation as text

`sindri` writes each data class from a text block. A data class is one record with
literal maps, so its text has a fixed shape, and a library for code generation adds only
a dependency.

### Why `sindri` is not an annotation processor

An annotation processor that uses the Trees API and JavaPoet is the alternative. It has
real advantages:

- It runs during `javac`, so a build needs no separate step.
- The compiler resolves each class name, so the tool needs no import map.
- JavaPoet writes the records, and the same `javac` pass compiles them with the
  application source.

The command wins for these reasons:

- **The processor cannot read a framework provider.** The Trees API gives a tree only for
  a class that the same compilation parses from source. For a class from a jar it gives
  `null`. The provider tree of each application holds framework providers.
- **The processor cannot write a data class again.** The compiler rejects a generated
  file for a type that the compilation holds already. The data classes sit in the source
  tree, and a service provider of the application constructs them.
- **The config is the one argument.** One application has a config for each protocol, and
  each config gives its own data classes. A processor can take the path as an option, such as `-Aconfig`, but it runs
  only inside `javac`. So the compiler must load the application source and its
  classpath to generate the data of one config. A command parses only the files that
  the config leads to.
- **The command is a Valkyrja Cli application.** Its output and its exit codes follow the
  rules of every other Cli application.

[`projects/sindri`](../../projects/sindri/README.md) holds the contract of the command.

---

## 7. Exception Handling Notes

- Catch a specific Valkyrja exception, and never `Exception`. The one exception is a
  boundary that turns every failure into an answer. The `ThrowableCaught` stage is such
  a boundary, so it catches `Throwable`
- Never declare `throws` for a Valkyrja exception, because each one extends
  `RuntimeException`. An entry point can declare the checked exception that its server
  raises
- Use `instanceof` in a catch block to test for a contract
  ([Catch the root](#catch-the-root))
- `ValkyrjaInvalidArgumentException` catches at `IllegalArgumentException` level

---

## 8. Build Tool — `sindri` Java

**Reference:** `projects/sindri`

- Separate Maven/Gradle artifact: `io.valkyrja:sindri`
- Dev/test scope only, and never in production. Give it a Gradle configuration of its
  own, so it reaches neither the compile classpath nor the runtime classpath. The framework has no
  dependency on a parser or a code generator
- The framework must publish a `-sources.jar`, so the build tool can read the source of
  each framework provider
- Generates the cache data classes

---

## 9. Contracts

### A contract is an `interface`

A class lists each contract after `implements`. The compiler checks the class, and a missing method is a compile error.

```java
public interface ChannelContract {
    int send(String message);

    void close();
}

public class MailChannel implements ChannelContract {
    @Override
    public int send(String message) {
        return 1;
    }

    @Override
    public void close() {}
}
```

An interface is the contract, and an abstract class is not, because a class can implement many interfaces and can extend
only one class. A record can also implement an interface, and it cannot extend a class.

```java
public class MailChannel implements ChannelContract, AutoCloseable
```

### An abstract class shares an implementation

A base implements the contract and holds the code that its subclasses share. The name of the base has no prefix, because
its package has the `abstract_` segment.

```java
package app.channel.abstract_;

public abstract class Channel implements ChannelContract {
    public int sendAll(List<String> messages) {
        return messages.stream().mapToInt(this::send).sum();
    }
}
```

### A contract has no default method

Java permits a `default` method on an interface. **A contract never declares one**
([`CONTRACTS.md`](../../convention/CONTRACTS.md#what-a-contract-is)). Shared behavior goes in an abstract class.

```java
// Wrong — each channel inherits an answer that it did not choose.
public interface ChannelContract {
    default boolean isReady() {
        return true;
    }
}

// Right — each channel gives its own answer.
public interface ChannelContract {
    boolean isReady();
}
```

### A contract can have a type parameter

```java
public interface RepositoryContract<T> {
    T find(String id);

    void save(T entity);
}
```

---

## 10. Entries

**The default HTTP entry must be `io.valkyrja.http.application.entry.App`**, on the `HttpServer` of the JDK. It is a
worker, so it extends `entry.abstract_.WorkerApp`. It needs no extra dependency, so it is the default, and not one more
runtime with a directory of its own.

**The worker entry of any other runtime must live in the package of its runtime**: `io.valkyrja.http.application.entry.<runtime>` or
`io.valkyrja.grpc.application.entry.<runtime>`. The runtimes are `jetty`, `netty` and `tomcat`. Each entry must be a thin
subclass of the `WorkerApp` of its protocol. The classes are `entry.jetty.JettyApp`,
`entry.netty.NettyApp` and `entry.tomcat.TomcatApp`. Each one extends the `entry.abstract_.WorkerApp` of its protocol,
which extends `entry.abstract_.App`.

**The entry for one request must be `io.valkyrja.http.application.entry.cgi.CgiApp`.** Java needs it beside `App`, because
`App` is a worker and every port supports CGI too ([`PORTS.md`](../../convention/PORTS.md)). A web server starts the process for
each request. `CgiApp` boots, serves that request, and returns. It has no server of its own, and it is
not a worker entry, so it extends `entry.abstract_.App` and not `WorkerApp`.

**In a starter app and in the template, each other entry must sit beside `App`**, in the package of the
protocol. The default HTTP entry is `app.http.App`, the entry for Jetty is `app.http.JettyApp`, and the entry for one request
is `app.http.CgiApp`.
[`APPLICATION.md`](../../projects/valkyrja/application/APPLICATION.md#entry-points) gives the reason.

### The SDK of a runtime is optional

**Each SDK must be a `compileOnly` dependency**: `jetty-server`, `jetty-ee10-servlet`, `netty-codec-http`,
`tomcat-embed-core`, `grpc-api`, and the gRPC transports `grpc-servlet-jakarta` and `grpc-netty-shaded`. This is the form that
Gradle has for the `suggest` of Composer.

- A `compileOnly` dependency is not transitive, and the published POM does not name it. So the framework brings no runtime
  into an application.
- An application adds the SDK of the runtime that it uses, as `implementation` in its own build.
- Every CI build that compiles `src` must declare the same `compileOnly` dependencies.

---

## 11. Request Data

The query, the form, the cookies and the uploaded files are collections that hold a list of values for each name
([`HTTP.md`](../../projects/valkyrja/http/HTTP.md)). The parameter map of the servlet API also maps a name to all its values.

- **Do not build a collection from that map**, because it merges the query and the form.
- **Use a `LinkedHashMap`**, and never `Map.of`, `Map.copyOf` or a `HashMap`. The collection must keep the names in the order
  each name first appears, and the `Map` contract promises no order.

---

## 12. Route Regexes

**The regex of a dynamic route must be a native anchored pattern (`^…$`)**, with no PCRE delimiters (`/^…$/`).
`java.util.regex.Pattern` takes no delimiters, so it reads the slashes as literal characters.

`HttpRouteAttributeReader` computes that regex, in a layer **above** the generator. So a golden snapshot of the generator
cannot reach the production path, and the port must have both of these guards:

- The golden test gives the dynamic route a regex that the `Processor` of the framework computes.
- `GenerateDataFromConfigCommandTest` pins the full escaped regex from end to end.

Keep both guards, also when you line up the tests with those of another port. One guard is enough only where the generator
computes the regex itself.

Warning: an assertion on a fragment, such as `(?<id>…)` alone, replaces no guard. A dependency update can change the
delimiters on both sides of the fragment, and that assertion still passes.
