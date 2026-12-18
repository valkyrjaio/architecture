# Http Struct

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

A **struct** turns untyped request data into a typed value. It declares the
fields it accepts, the rules each field satisfies, and whether unexpected data
is a failure. Use one wherever a handler would otherwise read raw input.

A struct is a closed set of fields, so a port declares it as whatever its
language uses for one.

## A request struct

A request struct implements `RequestStructContract` and declares one field per
value it accepts. `getValidationRules` returns the rules, which the Validation
component evaluates ([Validation](../../validation/README.md)).

```text
struct CreateUserRequestStruct implements RequestStructContract {

    field username

    static getValidationRules(request) {
        username = request.getParsedBody().get("username")

        return {
            "username": [
                new Required(username, "The username is required"),
                new NotEmpty(username, "The username must not be empty"),
            ],
        }
    }
}
```

| Method                                | Answers                                         |
| ------------------------------------- | ----------------------------------------------- |
| `getValidationRules`                  | the rules each field satisfies                  |
| `validate`                            | the validator for this request                  |
| `getDataFromRequest`                  | the declared fields, and nothing else           |
| `determineIfRequestContainsExtraData` | whether the request carries an undeclared field |

Name the struct on the route, and the framework's own middleware enforces it.

```text
@Route(path: "/users", name: "users.store", requestMethods: [RequestMethod.POST])
@RequestStruct(CreateUserRequestStruct.username)
@Handler([UserRouteProvider, "storeHandler"])
store() { }
```

`RequestStructMiddleware` runs at the stage that follows the match. It answers a
request that fails validation with `StatusCode.BAD_REQUEST`, and it answers a
request that carries an undeclared field with `StatusCode.PAYLOAD_TOO_LARGE`. The
handler then reads only the declared fields.

```text
data = CreateUserRequestStruct.getDataFromRequest(request)
```

Warning: the middleware enforces the struct, so a route that names a struct does
nothing until the middleware is scheduled. Schedule
`RequestStructMiddleware` globally, or on that route
([Middleware](../middleware/README.md)).

## A response struct

A response struct implements `ResponseStructContract` and maps an internal field
name to the name a client sees.

```text
struct UserResponseStruct implements ResponseStructContract {

    field id       = "userId"
    field username = "userName"
}
```

```text
@Route(path: "/users/{id}", name: "users.show")
@Parameter(name: "id", regex: Regex.ID)
@ResponseStruct(UserResponseStruct.id)
@Handler([UserRouteProvider, "showHandler"])
show() { }
```

`ResponseStructMiddleware` runs at the stage that follows the dispatch. It reads
the response body, keys the data by the declared names, and writes the body
back. A field absent from the data becomes a null in the output, so the shape
stays constant across responses.

Warning: the middleware acts only on a `JsonResponse`
([Message](../message/README.md#building-a-response)). A handler that returns
any other kind keeps the body it built, and the struct changes nothing.

`getStructuredData` performs the mapping where a caller wants it without the
middleware.
