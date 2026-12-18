# Queue Message

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

Message holds the job, its body, its headers, and the outcome a job settles as.
A job is a name and a body, and it travels between processes as the envelope.

## The factory builds the job

The job is a data object, so construction lives on a factory. `create` takes a
name and a body, and the client stamps the rest on the way out.

| Method      | Does                                  |
| ----------- | ------------------------------------- |
| `create`    | builds a job from a name and a body   |
| `fromArray` | builds a job from a decoded envelope  |
| `fromJson`  | builds a job from an encoded envelope |
| `toJson`    | encodes a job as the wire envelope    |

## The producer sets the retry policy

The ceiling, the holds and the ramp ride on the job, so the side that knows what
the work costs decides how often it runs again.

```text
job = factory.create("orders.charge-card", { orderId: order.id })
    .withMaxAttempts(3)
    .withDelayMs(30000)
    .withRetryDelayMs(5000)
    .withRetryDelayMultiplyByAttempt(true)
    .withPriority(10)

client.push(job)
```

| Changes                           | Holds                                               | Default |
| --------------------------------- | --------------------------------------------------- | ------- |
| `withMaxAttempts`                 | the ceiling before the job is dead-lettered         | 5       |
| `withDelayMs`                     | the hold before the job first becomes eligible      | 0       |
| `withRetryDelayMs`                | the hold before a retry                             | 1000    |
| `withRetryDelayMultiplyByAttempt` | whether the retry hold ramps with the attempt count | false   |
| `withPriority`                    | higher runs sooner, where the processor supports it | 0       |

`getRetryDelayForAttemptMs` returns the hold the next retry of this job waits.
With the ramp set it is the retry hold times the attempt count, and it is the
retry hold itself otherwise.

## The envelope

A job crosses process boundaries, and it often crosses ports. A job this
application publishes may run on an application in another language, so the
serialized form is a contract between the ports.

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

A field name is `snake_case` on the wire, and each port maps it to its own
casing internally. An absolute instant and a duration are both integer
milliseconds, in a field suffixed `_ms`, and that value is authoritative.

**A port may write a human-readable twin beside an instant, suffixed `_iso`.**
Nothing reads the twin, so it is there for a person reading a queue. A port that
writes one spells it `YYYY-MM-DDTHH:mm:ss.sssZ`: always UTC, always three
fractional digits, and the `Z` suffix rather than a numeric offset. RFC 3339
allows other spellings of one instant, so without a pinned spelling two ports
write different bytes for one job.

**No field holds a reference to a class, a type or a function.** A name is a
string and a body is data, so a consumer in another language reads the same job.

**Every field is always present.** An empty multi-map and an empty body are
written as empty rather than left out, so a consumer never distinguishes absent
from default. A consumer ignores a field it does not know, and it defaults a
field an older producer did not send.

## The body and the headers

The body is the data the handler reads. The headers are what a processor and a
middleware read.

```text
payload = job.getPayload()

orderId = payload.get("orderId")
```

| On the body | Does                                           |
| ----------- | ---------------------------------------------- |
| `has`       | answers whether a key holds a value            |
| `get`       | reads the value under a key                    |
| `getAll`    | reads every value                              |
| `with`      | returns a body with the given values           |
| `withAdded` | returns a body with the given values merged in |

```text
job = job.withAttributes(
    job.getAttributes().withAttribute("x-tenant", tenant.id),
)
```

| On the headers       | Does                                 |
| -------------------- | ------------------------------------ |
| `has`                | answers whether a name holds a value |
| `get`                | reads a name's values                |
| `getFirst`           | reads a name's first value           |
| `getLine`            | reads a name's values as one line    |
| `withAttribute`      | replaces a name's values             |
| `withAddedAttribute` | appends to a name's values           |
| `withoutAttributes`  | removes a name                       |

A job, a body and a set of headers are each immutable. Every change returns a
new one, so a middleware that rewrites a job hands the rewritten job on rather
than mutating what the caller holds.

## The outcome

What the pipeline hands back is a closed set of four.

| Outcome       | Means                                                  |
| ------------- | ------------------------------------------------------ |
| `ACK`         | the job succeeded, and the processor may forget it     |
| `RETRY`       | deliver the job again, after the retry hold            |
| `FAIL`        | the job failed, and retrying it will not help          |
| `DEAD_LETTER` | the job exhausted its attempts, or must not be retried |

| Asks             | Answers                                             |
| ---------------- | --------------------------------------------------- |
| `isTerminal`     | whether nothing further happens to this job         |
| `isDeadLettered` | whether the job goes to the dead-letter destination |

A closed set is what lets one pipeline drive every processor. Turning the
outcome into a processor's own signal is the whole job of the entry.
