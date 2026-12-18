# Grpc Routing

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## Declaring a service

Declare the service name on the class and the remote method on the method, where
the language has a marker for that. The collector reads each class a route
provider lists. The [end-to-end example](../README.md#an-end-to-end-example)
declares one service with each of these markers.

| Marker        | On       | States                                           |
| ------------- | -------- | ------------------------------------------------ |
| `@Service`    | a class  | the full service name, such as `example.Greeter` |
| `@Route`      | a method | the remote method's name, and which side streams |
| `@Middleware` | a method | one middleware class of this method              |

`@Middleware` is repeatable, so a method may carry several. The
[Middleware README](../middleware/README.md#middleware-on-one-method) says which
stage each class lands in.

### Declaring methods in a provider

A route provider returns the classes to scan and any prebuilt route, and the
application lists that provider in its config
([`PROVIDERS.md`](https://github.com/valkyrjaio/architecture/blob/26.x/convention/PROVIDERS.md)).
The component discovers nothing on its own.

```text
class AppGrpcRouteProvider implements GrpcRouteProviderContract {

    getControllerClasses() {
        return [GreeterController]
    }

    getRoutes() {
        return [
            new Route("/example.Greeter/SayGoodbye", [GoodbyeHandler, "sayGoodbye"]),
        ]
    }
}
```

A prebuilt route takes the full method, so a malformed one fails at boot rather
than on the first call. Each list is a literal with no conditional logic, because
the build tool reads the declaration rather than running it.

## Writing a handler

A handler takes the container and the route, and returns a service response. It
resolves the call from the container when it needs the messages, the metadata,
the deadline or the peer.

```text
sayHello(container, route) {
    call = container.getSingleton(ServiceCallContract)

    name = container.getSingleton(GreetingRepository).nameFor(call.getPeer().getAddress())

    return ServiceResponse.ok({ greeting: "Hello " + name })
}
```

Warning: a port that invokes the handler reflectively **constructs the
controller with no arguments**. A controller therefore resolves its dependencies
from the container inside the method, and it declares no constructor parameter.

Warning: resolve `ServiceCallContract` from the container rather than keeping a
reference. The router binds a copy of the call that carries the route, so a
reference taken at an earlier stage reads a call with no route.

Warning: a port that invokes the handler reflectively **rethrows the handler's
own throwable**. A reflective call wraps whatever the target threw, so
unwrapping it is required. Without it the `ThrowableCaught` stage sees the
reflection wrapper rather than the failure.
