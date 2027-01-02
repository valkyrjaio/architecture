# Queue

The Queue component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike. The protos in
[`projects/gleipnir/queue`](../../gleipnir/queue/message/JobContract.gleipnir) define the shape of each contract.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Queue takes a job and produces a job result. It is a **protocol component**, so
it runs the pipeline in [`LIFECYCLE.md`](../../../convention/LIFECYCLE.md) and shares
that pipeline's shape with Http, Cli and Grpc.

Queue differs from the other protocols in one way: nobody waits for the outcome. A
request has a caller to answer. A job is acknowledged, retried or dead-lettered
instead.

**The framework never depends on a specific broker.** The component holds no
broker client. It defines the job, the outcome and the pipeline, and a processor
is bridged in at the edge. "Processor" covers both a message broker and a managed
platform that delivers over HTTP.

---

## Hierarchy

| Subcomponent  | Holds                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------ |
| `Message`     | the job, its payload, its attributes, and the outcome enum                                 |
| `Routing`     | route data, collection, matching, dispatch, and the route stages                           |
| `Middleware`  | the contracts and the handlers of the other stages                                         |
| `Server`      | the job handler that runs the pipeline                                                     |
| `Client`      | the outbound client, for a job this application publishes                                  |
| `Throwable`   | the component's throwable contract and its exceptions                                      |
| `Application` | the queue application, its entry points, its component provider and its application config |

`Message` holds `Job`, `Payload`, `Attributes` and the outcome `Enum`. The
split mirrors Http: a job is the unit of work, a payload is its body, and
attributes are its headers.

---

## Structure

The component is the areas that every protocol has, plus the producing side.

| Area           | Holds                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------- |
| `Message/`     | the job, and the envelope it travels in                                                  |
| `Routing/`     | the jobs, and what turns a delivered message into one                                    |
| `Server/`      | the handler that runs a job end to end, and the result settler's contract in `Delivery/` |
| `Middleware/`  | one contract per stage that `Routing/` does not hold, and the handlers                   |
| `Client/`      | the producing side: putting a job on a queue                                             |
| `Application/` | the queue application, its entry points, its component provider and its config           |

`Application` takes the shape that every protocol's application takes
([`APPLICATION.md`](../application/APPLICATION.md#the-protocol-application)).

### `Message/`

| Directory  | Holds                                                      |
| ---------- | ---------------------------------------------------------- |
| `Job/`     | the job a consumer runs                                    |
| `Payload/` | the wire envelope, and the fields it always carries        |
| `Marker/`  | the markers a job carries, such as one that must not retry |

**The envelope's fields are always present.** An empty field is written as
present and empty rather than left out, so a consumer never distinguishes absent
from default.

### `Routing/`

| Directory     | Holds                                                                      |
| ------------- | -------------------------------------------------------------------------- |
| `Data/`       | a job's declaration                                                        |
| `Collection/` | the jobs, and the lookup a dispatcher uses                                 |
| `Collector/`  | reads the jobs that an attribute declares, in a port that reads attributes |
| `Dispatcher/` | calls the job's handler                                                    |
| `Middleware/` | the contracts and the handlers of the route stages                         |

**The route stages are `RouteMatched`, `RouteNotMatched` and `RouteDispatched`.**
`Routing/Middleware/` holds their contracts and their handlers, in the same
`Contract/` and `Handler/` directories as the `Middleware/` area. The service
provider of `Routing` binds their handlers. A route lists its middleware, and
`RouteMatched` and `RouteDispatched` receive the route, so the stages in
`Middleware/` would make the subcomponents depend on each other.

### `Middleware/`

This area holds the other stages: `JobReceived`, `ThrowableCaught`,
`SettlingResult` and `ResultSettled`. `Contract/` holds
**exactly one contract per stage**, named for the stage, and `Handler/` holds one
handler per stage that runs the middleware attached to it. The stages and their
names are in [`LIFECYCLE.md`](../../../convention/LIFECYCLE.md).

### `Client/`

The producing side is a **service component** nested here: one contract, one
adapter per queue the port speaks to, and a config contract for each.

### Order

| In                       | The order is                                      |
| ------------------------ | ------------------------------------------------- |
| the areas                | as the table above lists them                     |
| the message directories  | the job, the envelope, then the markers           |
| the middleware contracts | the stages, in the order the pipeline runs them   |
| the routing directories  | data, collection, collector, then what reads them |

---

## Using it

### Configure it and run a consumer

The application's Queue config declares the middleware scheduled at each stage,
one property per stage. The config contract lives in the `Application`
subcomponent ([`APPLICATION.md`](../application/APPLICATION.md#the-protocol-application)).

Which processor is bridged is the **entry's** own configuration, not the
component config's. The component config holds the pipeline and nothing about a
broker, which is what keeps the component free of any processor.

Running a consumer is the deployment's job. The framework ships the entries, not
a server and not a long-running command: point a process manager at the polling
entry, or point your existing web server at the entry that receives a sent job.

### Declare job routes

A job name routes to a handler, exactly as a path routes to a controller. Declare the
routes in a **route provider** listed in the config, as a literal list. In a port that
reads attributes, you can also declare one on the handler method
([`PROVIDERS.md`](../../../convention/PROVIDERS.md)).

The route's name is the job's `name` field on the wire. It is a plain string, so
renaming a handler class does not strand a job already in the queue.

A route states that name, its description, its handler, and the middleware
scheduled at each stage that runs after a route is matched.

### Write a handler

A handler receives the container and the route, and returns an outcome
([`HANDLERS.md`](../../../convention/HANDLERS.md)). It reads the job's payload and
attributes, does the work, and returns the outcome that describes what happened.

**Write every handler to tolerate a duplicate delivery**, because delivery is at
least once. The job's id is stable across every retry, so it is what an
idempotency check keys on.

### Publish a job

Resolve a **client** and publish. The client that runs the job at once, the one
that defers it to the end of the current unit of work, and the one that holds it
in memory are interchangeable with a durable client, so a test or a local run
needs no broker.

The **producer sets the retry policy**, not the consumer: the maximum attempts,
the initial delay, the retry hold, and whether that hold ramps with the attempt
count all ride on the job.

### Report an outcome

Return the outcome rather than throwing, where the handler knows what happened.
Throw only for a genuine failure, and let the `ThrowableCaught` stage map it.

Mark a throwable **non-retryable** when retrying cannot help, and it fails at once
instead of consuming the attempt budget.

Warning: catching the component's throwable contract does **not** bound the catch
to the component, because the non-retryable marker extends it. An application
throwable carrying that marker is caught too.

---

## The job envelope is a cross-port contract

A job crosses process boundaries and often crosses ports. A job this application
publishes may be consumed by an application in another language, so the
serialized form is a contract between ports rather than an internal detail.

**A job published by one port runs unchanged on every other port.** That is the
rule the envelope exists to satisfy, and it is why no field may hold a reference
to a class, a type or a function in the publishing language.

| Field                             | Holds                                                   |
| --------------------------------- | ------------------------------------------------------- |
| `id`                              | a producer-generated id, stable across every retry      |
| `name`                            | the routing key, a plain string, never a code reference |
| `producer`                        | provenance, for a trace; nothing branches on it         |
| `attributes`                      | the headers, as a name to values multi-map              |
| `attempts`                        | the delivery count, counting from one                   |
| `max_attempts`                    | the ceiling before the job is dead-lettered             |
| `priority`                        | higher runs sooner, where the processor supports it     |
| `delay_ms`                        | the hold before the job first becomes eligible          |
| `retry_delay_ms`                  | the hold before a retry                                 |
| `retry_delay_multiply_by_attempt` | whether the retry hold ramps with the attempt count     |
| `enqueued_at_ms`                  | when the job was first published                        |
| `modified_at_ms`                  | when the envelope was last rewritten                    |
| `payload`                         | the body, self-contained, with no code reference        |

### Encoding rules

- **A field name is `snake_case` on the wire.** Each port maps it to its own
  casing internally and never changes the wire name.
- **An absolute instant is epoch milliseconds**, in a field suffixed `_ms`, and
  that value is authoritative. A port may write a human-readable twin suffixed
  `_iso` beside it. Code never reads the twin, and the `_ms` value wins on any
  disagreement. A twin is spelled `YYYY-MM-DDTHH:mm:ss.sssZ`: always UTC, always
  three fractional digits, and the `Z` suffix rather than a numeric offset. RFC
  3339 allows other spellings of one instant, so without a pinned spelling two
  ports write different bytes for one job.
- **A duration is integer milliseconds**, suffixed `_ms`, with no twin.
- **Every field is always present.** There is no omit-when-default. An empty
  multi-map and an empty payload are written as empty rather than dropped, so
  absent and default are never ambiguous.
- **A consumer ignores an unknown field**, and defaults a field an older producer
  did not send. So the envelope gains a field without breaking an older producer.
- **The body is last**, because a payload can be large.

---

## The outcome

What the pipeline hands back is a closed set:

| Outcome       | Means                                                  |
| ------------- | ------------------------------------------------------ |
| `ACK`         | the job succeeded, and the processor may forget it     |
| `RETRY`       | deliver the job again, after the retry hold            |
| `FAIL`        | the job failed, and retrying it will not help          |
| `DEAD_LETTER` | the job exhausted its attempts, or must not be retried |

A job with the outcome `FAIL` or `DEAD_LETTER` goes to the dead-letter destination.
A job that no route has gets `FAIL`, and the middleware of `RouteNotMatched` can
replace that outcome.

A closed set is what lets one processor-agnostic pipeline drive every processor.
Turning the outcome into a processor's own signal is the whole job of the code at
the edge.

### Mapping a throwable to an outcome

A throwable caught in the pipeline becomes an outcome. The defaults every port
starts from:

- a throwable with no further meaning becomes `RETRY`, unless the attempt count
  reached the ceiling, in which case it becomes `DEAD_LETTER`
- a throwable marked non-retryable becomes `FAIL` at once
- a shutdown becomes `RETRY` with no attempt penalty, because the work never ran

A throwable marked non-retryable carries a marker contract. Warning: catching the
component's own throwable contract does **not** bound the catch to the component,
because the non-retryable marker extends it. An application throwable that
carries the marker is caught too.

---

## Who performs a retry

The processor decides, and the code at the edge hides the difference:

| Model              | The retry is owned by | Because                                    |
| ------------------ | --------------------- | ------------------------------------------ |
| framework re-queue | the framework         | the processor has no native retry          |
| processor-owned    | the processor         | the processor has a native redelivery loop |

Under **framework re-queue**, the framework publishes a modified copy of the job:
the attempt count incremented, the modification time stamped, and the retry hold
applied. The attempt count and the modification time are authoritative on the
envelope. The producer's initial delay is not applied again.

Under **processor-owned** redelivery, the framework translates the outcome into
the processor's native signal and the processor owns the loop, its backoff and
its counter. The attempt count arrives from the processor and is normalized onto
the job. The envelope is not rewritten.

The handler and the middleware are identical under both. They receive a
normalized job and return an outcome, blind to which model is in use.

---

## Who initiates a delivery

This is the real split, and it is not about which server runs:

| Initiator     | Means                                                                   |
| ------------- | ----------------------------------------------------------------------- |
| the framework | the framework polls the processor, in a long-running loop               |
| the processor | the processor sends a request, and reads the response as the settlement |

**Polling needs no server.** It is a plain long-running process, kept alive by a
process manager, and every language runs one. The entry boots the application
once and gives each job its own child container.

**Being sent a job needs a server**, because something must receive the request.
A port ships this on the language's built-in HTTP handling, so no external server
is required, and a persistent runtime gets its own entry.

**Per-processor logic is never duplicated per runtime.** A runtime entry is thin
plumbing that composes reusable pieces: one that maps an arrival into a job,
and one that settles an outcome back. The second one implements
`ResultSettlerContract`, and the job handler calls it
([`LIFECYCLE.md`](../../../convention/LIFECYCLE.md#the-delivery-contract)). So the
count is the runtimes plus the processors, never the runtimes multiplied by the
processors.

The mapping for a sent job takes the framework's **own** normalized request type,
never a runtime's native request, so it reuses Http's existing runtime mapping
and never repeats that work.

**The dependency runs one way.** Http imports nothing from Queue. Queue imports
Http types in one class only: `Application/Entry/PushApp`, the entry that
receives a sent job.

**Queue lists Http as an optional dependency, for `PushApp` only.** A
deployment that only polls never loads `PushApp`, so it needs no Http. A
package that ships Queue alone lists Http as its optional dependency.

---

## Publishing a job

The **client** publishes. It is the produce side, and it lives in the component
beside the consume pipeline, exactly as Http's client does.

A client per processor is cheap, because publishing is serialize-and-send. The
framework also ships clients that never leave the process: one that runs the job
at once, one that defers it to the end of the current unit of work, and one that
holds it in memory for a test.

A publish returns nothing when the processor accepted the job, and it throws when
the processor refuses it.

---

## Delivery guarantees

**Delivery is at least once.** A processor redelivers on a timeout or a negative
acknowledgement, so the same job can arrive twice. A handler tolerates duplicate
delivery, and the stable job id is what makes that possible.

An ownership window, a visibility timeout or a lease is a **processor concern**
handled at the edge. It is not a field on the job and not a framework contract.

---

## Permitted variation

| Variation                           | Reason                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------- |
| which processors a port bridges     | each ecosystem has its own clients available, and the component bridges none itself |
| the runtime entry for a sent job    | each language has its own server runtimes                                           |
| the human-readable time twin        | a port may write it or omit it; code never reads it                                 |
| an `Attribute` routing subcomponent | reading attributes is optional                                                      |
| a `Collector` routing directory     | only a port that reads attributes needs one                                         |

Nothing else varies. The envelope, the outcome set and the pipeline are identical
in every port.
