# Queue Server

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

Server is the consume side. The job handler runs a delivered job end to end, and
the component ships the middleware that turns a throwable into an outcome.

## Running a consumer

Running a consumer is the deployment's job. The framework ships the entry
points, and it ships neither a server nor a long-running command.

| Deployment     | Means                                                  |
| -------------- | ------------------------------------------------------ |
| polling        | the framework asks the processor for the next job      |
| being sent one | the processor sends the job, and reads the answer back |

**Polling needs no server.** Point a process manager at the polling entry for
your processor. The entry boots the application once, and it gives each job its
own child container ([Container](../../container/README.md) covers the child
container).

**Being sent a job needs something that receives the delivery.** Point your
deployment at the entry that receives a sent job. A deployment that only polls
loads none of that.

The handler and the middleware are identical either way. They take a job and
return an outcome, blind to how the job arrived.

## The job handler

The job handler declares `run` as the entry point a consumer calls, and `handle`
as the method that produces the outcome from the first five stages. `run`
calls `settle` itself. An entry that calls `handle` instead calls `settle` with
the result, settles the result that `settle` returns, then passes that same
result to `terminate`.

## Mapping a throwable to an outcome

A throwable caught in the pipeline becomes an outcome, and the retry-policy
middleware is what maps it.

| The throwable            | Becomes                                  |
| ------------------------ | ---------------------------------------- |
| a shutdown               | `RETRY`, with no attempt spent           |
| one marked non-retryable | `FAIL`, at once                          |
| anything else            | `RETRY`, or `DEAD_LETTER` at the ceiling |

A `RETRY` that reaches the ceiling becomes `DEAD_LETTER`, whichever stage
produced it.

[Throwable](../throwable/README.md) names the shutdown exception and the
non-retryable marker.
