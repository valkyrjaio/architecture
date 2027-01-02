# Application Lifecycle

How a Valkyrja application handles one unit of work: the stages it passes
through, their order, what is guaranteed at each one, and the names every
language port shares.

This is the definition the ports are built from. Each port's own `LIFECYCLE.md`
carries the same content with that language's entry points, bootstrap sequence
and examples added.

It holds no code example of its own, because an example has to pick one language.

---

## One pipeline, four protocols

A protocol is a way work arrives. Valkyrja has four, and each one runs the same
pipeline over a different unit of work.

| Protocol | Unit of work | Outcome            |
| -------- | ------------ | ------------------ |
| Http     | a request    | a response         |
| Grpc     | a call       | a service response |
| Queue    | a job        | a job result       |
| Cli      | an input     | an output          |

The pipeline is identical in the middle and differs only at the two edges. The
entry stage names the arrival, and the exit stages name the irreversible act
that ends the work.

---

## The stages

| #   | Http              | Grpc              | Queue             | Cli               | Runs                                  |
| --- | ----------------- | ----------------- | ----------------- | ----------------- | ------------------------------------- |
| 1   | `RequestReceived` | `CallReceived`    | `JobReceived`     | `InputReceived`   | always                                |
| 2   | `RouteMatched`    | `RouteMatched`    | `RouteMatched`    | `RouteMatched`    | a route was found                     |
| 3   | `RouteNotMatched` | `RouteNotMatched` | `RouteNotMatched` | `RouteNotMatched` | no route was found                    |
| 4   | `RouteDispatched` | `RouteDispatched` | `RouteDispatched` | `RouteDispatched` | the route handler returned an outcome |
| 5   | `ThrowableCaught` | `ThrowableCaught` | `ThrowableCaught` | `ThrowableCaught` | a throwable was caught                |
| 6   | `SendingResponse` | `SendingResponse` | `SettlingResult`  | —                 | always                                |
| 7   | `ResponseSent`    | `ResponseSent`    | `ResultSettled`   | `ProcessExiting`  | always                                |

Stages 2 to 5 are the same four names in every protocol. Only stage 1, stage 6
and stage 7 carry a protocol-specific name.

**A cancelled Grpc call skips every remaining stage before stage 6.** The framework checks
for a cancellation between two steps, and it answers the call with a response
([`GRPC.md`](../projects/valkyrja/grpc/GRPC.md#cancellation-is-cooperative)).

**Cli has no stage 6.** A command writes output at any point in the pipeline, so
there is no single moment before the write for a stage to occupy. Every other
protocol produces its outcome once, at one place, so stage 6 has a moment to
hold.

**Cli has a stage 7.** `ProcessExiting` runs after the output is written and
before the process ends. It is the terminal stage, and it holds the same slot
that `ResponseSent` and `ResultSettled` hold.

---

## What the stage names mean

The name states when the stage runs. A reader who knows the rule can place a new
stage without being told where it goes.

1. **An object and a past participle.** `RequestReceived`, `RouteMatched`,
   `ThrowableCaught`. The object says what the stage is about, and the participle
   says the thing already happened. This is the dominant form, and stages 1 to 5
   all take it.
2. **Stage 6 is a gerund.** `SendingResponse`, `SettlingResult`. The gerund says
   the irreversible act is about to happen. Code at this stage can still change
   the outcome.
3. **Stage 7 is a past participle.** `ResponseSent`, `ResultSettled`. The
   participle says the act happened. Code at this stage cannot change the
   outcome.
4. **Stage 6 and stage 7 are a matched pair over one object.** `SendingResponse`
   pairs with `ResponseSent`, and `SettlingResult` pairs with `ResultSettled`.

`ProcessExiting` is the one gerund in a stage-7 slot, and the rule explains it.
The irreversible act the name precedes is the process exit, not the write. The
write already happened, so nothing at that stage can change the output.

A stage name is shared vocabulary. Every port uses the same one, so the name
means the same thing wherever it is read.

---

## What each stage guarantees

A guarantee is what code at that stage may rely on, and what it may change.

| Stage | May rely on                                         | May change                                |
| ----- | --------------------------------------------------- | ----------------------------------------- |
| 1     | the unit of work, nothing routed yet                | the unit of work, or the outcome directly |
| 2     | a matched route                                     | the route, or the outcome directly        |
| 3     | no route matched, and a default outcome             | the outcome                               |
| 4     | the handler ran, and produced an outcome            | the outcome                               |
| 5     | a throwable, and a default outcome built from it    | the outcome                               |
| 6     | the outcome of the earlier stages, not yet acted on | the outcome                               |
| 7     | the act completed                                   | nothing                                   |

Stage 1 and stage 2 can **short-circuit**: code there returns an outcome instead
of the unit of work, and every remaining stage before 6 is skipped. Stage 6 and
stage 7 still run, because they always run.

**Every stage after stage 1 receives the unit of work that was dispatched.** Code at
stage 1 can return another request, call, job or input, and the router dispatches that
one. Nothing replaces the unit of work after the dispatch, so every later stage sees the
same one. When stage 1 short-circuits, nothing is dispatched, and the later stages receive
the unit of work that arrived. [The server handler](#the-server-handler) says where a port
keeps it.

Stage 7 is where work that the caller never waits for belongs. The outcome is
already delivered, so a log write, a cache write, or a dispatched event costs the
caller nothing.

---

## What each stage is for

The guarantee decides what belongs at a stage. These are the uses each stage
exists to serve, and they are the same in every protocol.

**Stage 1 — the arrival.** Nothing is routed yet, so this is the only stage that
sees every unit of work, including one that matches no route. It holds the
concerns that apply to all of them: a maintenance-mode check, rate limiting, and
a full-outcome cache lookup. Code here can answer immediately and skip the rest.

**Stage 2 — a route matched.** The route is known and the handler has not run, so
this is where a decision about **this** route belongs: authentication,
authorization, resolving a tenant, validating input. Code here can answer
immediately instead of letting the handler run.

**Stage 3 — no route matched.** A default outcome already exists, so this stage
exists to replace it: a custom not-found page, or a fallback that handles the
unmatched work itself.

**Stage 4 — the handler ran.** The outcome exists and is not yet final. This is
where the outcome is transformed: adding a header, reshaping a body, recording
what the handler produced.

**Stage 5 — a throwable was caught.** The stage receives the throwable and a
default outcome built from it, so it holds error reporting and the
application's own error presentation. Returning an outcome here is what turns a
failure into a reply.

**Stage 6 — the act is about to happen.** Nothing has been committed, and no later stage
can change the outcome. So this stage holds compression, a header that depends on the
finished body, and a cache-control decision. After stage 6, the Http handler adds only the
[collected cookies](../projects/valkyrja/http/HTTP.md#the-response-cookie-collection).

**Stage 7 — the act happened.** Nothing can change the outcome. This is where
deferred side effects belong, and it is the stage that makes a slow side effect
free to the caller.

Warning: stage 6 and stage 7 **always run**, including after a short-circuit at
stage 1 and after a throwable at stage 5. Code at either one cannot assume a
route was matched or a handler ran.

---

## The names each stage generates

One stage name produces three identifiers, and a port derives all three from it
rather than inventing any of them.

| Identifier              | Shape                       | Holds                                               |
| ----------------------- | --------------------------- | --------------------------------------------------- |
| the middleware contract | `<Stage>MiddlewareContract` | what an application implements to run at that stage |
| the handler contract    | `<Stage>HandlerContract`    | what the framework calls to dispatch that stage     |
| the handler method      | `<stage>`                   | the method of that contract that runs the stage     |

The handler method carries the stage name, so one class can implement several
stages without a method collision. A handler contract declares that one
method and `add`, which registers middleware of its own stage. No contract is
shared between the handlers, because each one takes middleware of its own type.

A port spells the method in its own convention and changes nothing else. The
identifier is the vocabulary; the casing is syntax.

### Middleware is appended, never deduplicated

Middleware registered at a stage runs in registration order, and the framework
**never** removes a repeat. Scheduling the same class twice at one stage runs it
twice, including when the two registrations spell the name differently.

A duplicate is the application's own defect, and the framework does not hide it.
This also binds the generated form: data the build tool writes mirrors what the
run-time walk produces, duplicate included, so the cached path and the uncached
path behave identically ([`DATA_CACHE.md`](DATA_CACHE.md)).

---

## The server handler

Each protocol has one class that owns the pipeline, named for the unit of work it
takes: `RequestHandler`, `ServiceHandler`, `JobHandler`, `InputHandler`. Every
server handler contract declares the same three steps, and `run`, which calls the
three in order.

| Step    | Http        | Grpc        | Queue       | Cli      | Does                                         |
| ------- | ----------- | ----------- | ----------- | -------- | -------------------------------------------- |
| produce | `handle`    | `handle`    | `handle`    | `handle` | runs stages 1 to 5, and returns the outcome  |
| deliver | `send`      | `send`      | `settle`    | `write`  | runs stage 6 where one exists, then delivers |
| finish  | `terminate` | `terminate` | `terminate` | `exit`   | runs stage 7                                 |

`handle` and `run` take the unit of work. The other two steps take the unit of
work and the outcome. The deliver step returns the outcome that it delivered, and
the finish step takes that outcome. `run` returns nothing.

**One handler serves one unit of work.** A persistent runtime builds a new handler
for each unit, so a handler can hold the state of its unit.

**The container holds the unit of work that was dispatched.** The handler binds the unit of
work that it gives to stage 1, and then binds the one that stage 1 returned before it
calls the router. Before stage 5, stage 6 and stage 7, the handler reads the unit of work
from the container and passes that one to the stage. It passes the argument of the step
only when the container holds none, which happens when a caller calls a step without
`handle`.

Nothing is dispatched when stage 1 returns an outcome or throws. The container then still
holds the unit of work that stage 1 received, and the later stages receive that one.

**A server handler names a step for the work of the step.** The stage names belong
to the middleware and to the stage handlers. A step can run a stage, as
`Router::dispatch` runs the routing stages, and the step keeps its own name.

**Cli delivers without a stage**, because Cli has no stage 6. `write` writes the
messages that the command did not write.

**The finish step runs after a failed delivery.** `run` calls `terminate`, and the
throwable then leaves `run`. `terminate` gets the outcome that stage 6 returned,
because a later stage sees what the earlier ones did. Otherwise a response cache
in stage 7 misses the `no-store` that stage 6 added, and it stores a page that
belongs to one visitor. When stage 6 itself threw, `terminate` gets the outcome
that `handle` returned. In Http, the response has the
[collected cookies](../projects/valkyrja/http/HTTP.md#the-response-cookie-collection) in both
cases. The handler keeps the response to which `send` added them. When stage 6 itself
threw, `run` adds them to the response that `handle` returned.

The deliver step throws and returns nothing, so the handler keeps the outcome of
stage 6 as state of its unit, and `run` passes that one on. An open Grpc stream
runs stage 6 before the outcome exists. Its `terminate` gets the final response,
with which `send` closes the stream.

Cli is different, because it can still report the failure. It runs
`ThrowableCaught`, writes the report, and passes the report to `exit`.

**A throwable that leaves `handle` ends the run.** No outcome exists, so no later
step runs. This is the one exception to the stages that always run. Debug mode
causes it, because `handle` then rethrows a throwable instead of building an
outcome from it. An open Grpc stream is different, because its caller waits for a
status: `run` closes the stream and then runs stage 7
([`GRPC.md`](../projects/valkyrja/grpc/GRPC.md#the-call-shapes)).

**An entry that must change the outcome calls the steps itself.** The entry calls
`handle`, changes the outcome, and passes the outcome to the deliver step. A queue
that caps its retries is one example. Every other entry calls `run`.

Warning: pass the outcome that the deliver step returns to the finish step. Stage 6
can replace the outcome, so the outcome that `handle` returned can be one that
nobody received.

### The delivery contract

A server handler does not know its runtime, and a server adapter does not know the
handler. One **delivery contract** for each protocol joins the two.

| Protocol | Contract                 | Methods                               | Default                                              |
| -------- | ------------------------ | ------------------------------------- | ---------------------------------------------------- |
| Http     | `ResponseSenderContract` | `send(request, response)`             | writes to the runtime's own output, where one exists |
| Grpc     | `OutboundStreamContract` | `sendHeaders`, `sendMessage`, `close` | none                                                 |
| Queue    | `ResultSettlerContract`  | `settle(job, result)`                 | none                                                 |
| Cli      | `OutputWriterContract`   | `write(input, output)`                | writes the output's messages                         |

Grpc has three methods because a streaming call sends messages before its outcome
exists. `OutboundStreamContract` stays in `Message/Stream/Contract/`, with the other
stream contracts. Each other component holds its contract in
`Server/Delivery/Contract/`.

**The handler takes the delivery object in its constructor.** No server handler
method takes one, and no method takes a runtime's own type.

```text
class RequestHandler implements RequestHandlerContract {

    constructor(..., responseSender) {}

    send(request, response) {
        dispatched = this.getDispatchedRequest(request)
        response = this.sendingResponseHandler.sendingResponse(dispatched, response)
        response = this.withCollectedCookies(response)

        this.container.setSingleton(ResponseContract, response)
        this.responseSender.send(request, response)

        return response
    }
}
```

A delivery method that takes the unit of work receives the one that arrived. The delivery
object is not a stage. A queue that publishes a job again for a retry makes its copy from
the job that arrived, so the copy never holds a change that stage 1 made.

**An adapter binds its own delivery object for each unit of work.** The adapter
binds the object in the child container, then resolves the handler from that child
container and calls `run`. An entry that handles one unit and exits has no child
container, so it binds the object in the application's own container.

```text
child.setSingleton(ResponseSenderContract, new ServerResponseSender(serverResponse))

child.getSingleton(RequestHandlerContract).run(request)
```

Warning: never resolve a server handler from the parent container of a persistent
runtime. A child reuses an instance that the parent built. Every unit of work then
delivers through the parent's object.

**A protocol with no default binds none.** Resolving the handler then fails, which
is better than an outcome that nobody receives. An entry that has no receiver, such
as the Queue entry that runs one job, binds an object that does nothing. The
README that describes the entry says so.

---

## The routing stages are a router concern

Stages 2 to 5 exist because routing exists. A protocol resolves a route from the
unit of work, dispatches the route's handler, and reports a failure to match. A
component with no routing has no pipeline, so it has no stages: the Event
component dispatches a listener directly and takes no middleware.

---

## What belongs in a port's own document

This document stops at the shape. A port's `LIFECYCLE.md` holds:

- the entry point classes, and the runtime each one serves
- the bootstrap sequence, and how the port loads its components
- the worker model for a persistent runtime, and how it isolates state
- every code example

A port's document restates the shape above and adds its examples, so the two read
alike. What a port must **not** do is change a statement while restating it: this
file is where a stage, an order or a guarantee is decided, and a port that
disagrees here is reporting its own defect.
