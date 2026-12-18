# Http Routing

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

The Routing subcomponent holds the routes. It matches a request to a route, and
it calls that route's handler.

## Declaring routes

A route states its path, the methods it answers, its name, and its handler. An
application declares its routes in a **route provider**, which implements
`HttpRouteProviderContract` and returns two lists.

| Method                 | Returns                                      |
| ---------------------- | -------------------------------------------- |
| `getControllerClasses` | the classes a collector reads a marker from  |
| `getRoutes`            | the routes the provider built itself as data |

A provider returns one list, or both. Return an empty list for the way the
provider does not use.

### On a controller method, with a marker

A port whose language has a marker on a method declares the route there, beside
the code the route serves. The provider lists the class, and a collector reads
each marker.

```text
class UserRouteProvider implements HttpRouteProviderContract {

    getControllerClasses() {
        return [UserController]
    }

    getRoutes() {
        return []
    }
}
```

```text
class UserController {

    @Route(path: "/users", name: "users.index")
    @Handler([UserRouteProvider, "indexHandler"])
    index() { }

    @Route(path: "/users", name: "users.store", requestMethods: [RequestMethod.POST])
    @Handler([UserRouteProvider, "storeHandler"])
    store() { }
}
```

The marker declares the route. The marker does not make the framework call the
method it sits on. The route's handler makes that call, and `@Handler` names
the handler. A route that names no handler is rejected where the routes are
collected, rather than at the first request that reaches it.

The marker repeats, so one method serves several paths. Each marker declares its
own route with its own name.

```text
@Route(path: "/", name: "home")
@Route(path: "/welcome", name: "welcome")
@Handler([HomeRouteProvider, "homeHandler"])
home() { }
```

The default request methods are `HEAD` and `GET`. Name `requestMethods` to serve
anything else.

### As data, in the provider

A route is also a data object the provider constructs. Use this where the route
has no controller class, or where another system generates the routes.

```text
class UserRouteProvider implements HttpRouteProviderContract {

    getControllerClasses() {
        return []
    }

    getRoutes() {
        return [
            new Route(
                path: "/users",
                name: "users.index",
                handler: [self, "indexHandler"],
            ),
            new DynamicRoute(
                path: "/users/{id}",
                name: "users.show",
                regex: "",
                parameters: [new Parameter(name: "id", regex: Regex.ID)],
                handler: [self, "showHandler"],
            ),
        ]
    }
}
```

Pass an empty `regex`. The **processor** builds the full match pattern from the
path and the parameters, so a declaration states the path and leaves the pattern
to the framework.

A `Route` and a `DynamicRoute` take the same arguments the marker takes:
`requestMethods`, the five per-route middleware lists, `requestStruct` and
`responseStruct`.

### Listing the providers

The application's component provider returns the route providers from
`getHttpProviders`, and the application's config lists the component provider.

```text
class AppComponentProvider implements ComponentProviderContract {

    getHttpProviders(app) {
        return [new UserRouteProvider()]
    }

    getContainerProviders(app) {
        return [new UserServiceProvider()]
    }

    // ...one method per kind of provider, each returning a list
}
```

`getContainerProviders` returns the service providers that bind the controllers
and the middleware. Every class a handler or a stage resolves needs a binding.

### Know when routes are collected

**Debug mode decides where the collection comes from.** With debug mode on, the
framework builds the collection from the route providers. With it off, the
framework reads the routing data. A generated class supplies that data where one
exists. Where none exists, the framework builds the data from the same
providers at boot.

Either way the collection is built **once**, on the first resolution of it. A
persistent runtime builds it once per process rather than once per request. So a
route that appears in development and not in production is a generated class
that was not regenerated.

A built-in command lists every registered route, which is how you confirm what
the collection holds.

## Writing a handler

A handler is a typed callable. It receives the container and the matched route,
and it returns a response. The framework does not find a handler by name, so a
handler is named in the declaration and nowhere else.

```text
class UserRouteProvider implements HttpRouteProviderContract {

    // ...the two list methods

    static indexHandler(container, route) {
        return container.getSingleton(UserController).index()
    }

    static showHandler(container, route) {
        id = route.getParameter("id").getValue()

        return container.getSingleton(UserController).show(id)
    }
}
```

A handler resolves the controller rather than constructing it, so the controller
takes its own dependencies. Register the controller in a service provider
([Container](../../container/README.md) covers providers and `publishers`):

```text
class UserServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            UserController: [self, "publishUserController"],
        }
    }

    static publishUserController(container) {
        container.setSingleton(UserController, new UserController())
    }
}
```

A handler receives the route as a `RouteContract`. **A parameter is read from a
`DynamicRouteContract`** instead. That is the kind a route with a captured
segment carries. So a port with a static type system narrows the route before it
reads a parameter.

The matched route is also on the container under `RouteContract`, so a service
deep in the call reads the route without the handler passing it down.

**Declare the handler as a reference the build tool can read.** A reference to a
class and a method name is written in a generated data class. An anonymous
function is not, so a route that carries one is lost from a cached run.

## Taking parameters from the path

A path segment in braces captures a value, and the route becomes a **dynamic
route**. Declare one parameter per captured segment.

| Parameter declares | Says                                         |
| ------------------ | -------------------------------------------- |
| `name`             | which segment it captures                    |
| `regex`            | the constraint the value satisfies           |
| `cast`             | the type the value is converted to           |
| `isOptional`       | whether the segment may be absent            |
| `default`          | the value to use where the segment is absent |
| `shouldCapture`    | whether the segment's value is stored at all |
| `value`            | the matched value, which the matcher sets    |

A declaration does not set `value`. The matcher sets it, and the handler reads
it.

```text
@Route(path: "/articles/{slug}", name: "articles.show")
@Parameter(name: "slug", regex: Regex.SLUG)
@Handler([ArticleRouteProvider, "showHandler"])
show() { }
```

A port may place the marker on a method parameter instead. Both places collect
the same way.

Warning: the parameter marker does not repeat on a method. A path that captures
more than one segment places one marker per method parameter.

```text
@Route(path: "/{year}/{month}", name: "archive.show")
@Handler([ArchiveRouteProvider, "showHandler"])
show(
    @Parameter(name: "year", regex: Regex.NUM) year,
    @Parameter(name: "month", regex: Regex.NUM) month,
) { }
```

The framework ships a set of named patterns, so a declaration names a shape
rather than spelling a pattern.

| Pattern                                  | Matches                            |
| ---------------------------------------- | ---------------------------------- |
| `Regex.NUM`, `Regex.ID`                  | digits                             |
| `Regex.SLUG`                             | letters, digits and dashes         |
| `Regex.ALPHA`                            | letters                            |
| `Regex.ALPHA_NUM`                        | letters and digits                 |
| `Regex.ALPHA_NUM_UNDERSCORE`             | letters, digits and the underscore |
| `Regex.UUID`, `Regex.ULID`, `Regex.VLID` | an identifier of that format       |
| `Regex.ANY`                              | anything                           |

### Cast the matched value

A matched value arrives as a string. **A cast converts the value before the
handler runs**, so the handler reads a typed value and never parses a string.

```text
@Route(path: "/users/{id}", name: "users.show")
@Parameter(name: "id", regex: Regex.ID, cast: new Cast(CastType.int))
@Handler([UserRouteProvider, "showHandler"])
show() { }
```

```text
static showHandler(container, route) {
    // An int, because of the cast. A raw string without one.
    id = route.getParameter("id").getValue()

    return container.getSingleton(UserController).show(id)
}
```

`Cast` and `CastType` belong to the Type component, which declares the named
types. A cast also takes a type of your own. A cast with `convert` set to false
hands the handler the framework's type object rather than the raw value.

### An optional parameter

Mark the segment optional, and give the parameter a default. The matcher uses
the default where the segment is absent.

```text
@Route(path: "/articles/{page?}", name: "articles.list")
@Parameter(name: "page", regex: Regex.NUM, isOptional: true, default: "1")
@Handler([ArticleRouteProvider, "listHandler"])
list() { }
```

## Refining a declared route

A declaration is refined rather than repeated. **Which modifier reaches the
whole class is part of the contract.**

| Modifier   | Declared on                        | Applies to                                        |
| ---------- | ---------------------------------- | ------------------------------------------------- |
| path       | the class or a method              | every route in the class, or that method's routes |
| name       | the class or a method              | the same                                          |
| middleware | a method                           | that method's routes, and it repeats              |
| parameter  | a method, or one of its parameters | that method's routes                              |

A path or a name on the class is how a group of related routes shares its prefix
without each route restating it. On a class the modifier prefixes. On a method
the modifier appends.

```text
@Path("/admin")
@Name("admin")
class AdminController {

    // The path is /admin/dashboard, and the name is admin.dashboard.
    @Route(path: "/dashboard", name: "dashboard")
    @Handler([AdminRouteProvider, "dashboardHandler"])
    dashboard() { }

    // The method modifier appends: /admin/reports/export.
    @Path("/export")
    @Route(path: "/reports", name: "admin.reports.export")
    @Handler([AdminRouteProvider, "exportHandler"])
    export() { }
}
```

A request-method modifier **adds** to the route's methods rather than replacing
them. To serve one method only, name `requestMethods` on the declaration.

```text
// The route answers the default HEAD and GET, and PATCH as well.
@Patch
@Route(path: "/users/{id}", name: "users.update")
@Parameter(name: "id", regex: Regex.ID)
@Handler([UserRouteProvider, "updateHandler"])
update() { }
```

Middleware and a parameter do not reach the class. A group that shares
middleware schedules it per route, or globally in the config.

To share a whole set of defaults across a group, declare a route marker of your
own that carries them. A collector collects a marker by what it extends, so a
marker of your own collects like any other.

```text
class UserRoute extends Route {

    construct(path, name) {
        super(
            path: "/users" + path,
            name: "users." + name,
            routeMatchedMiddleware: [AuthMiddleware],
        )
    }
}
```

```text
class UserController {

    @UserRoute(path: "/{id}", name: "show")
    @Parameter(name: "id", regex: Regex.ID)
    @Handler([UserRouteProvider, "showHandler"])
    show() { }
}
```

Every route declared that way carries the path prefix, the name prefix and the
middleware. The same works for a route built as data: extend the data object,
and return your own from the provider.

## Generating a url

A named route generates its own url. `UrlContract` takes the name and the
parameters, and it returns the path.

```text
path = url.getUrl("users.show", { id: 42 })  // /users/42
path = url.getUrl("users.index", {})         // /users
```

**Generate a url rather than writing a path literal.** A generated url follows a
path change, and a literal becomes a stale link that nothing reports.

A static route supplies an empty parameter set rather than omitting the
argument, so one call shape serves both kinds of route.

To redirect to a route by its name, use `RoutingResponseFactoryContract`. It
builds the path from the route rather than from a literal.

```text
redirect = routingResponseFactory.createRouteRedirectResponse("users.show", { id: 42 })
```
