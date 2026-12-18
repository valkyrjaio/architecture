# Queue Throwable

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

Every throwable the component throws implements `QueueThrowable`. Each
subcomponent adds a contract of its own over it, so a caller can catch the
failures of one subcomponent alone.

| Throwable                       | Is                                                        |
| ------------------------------- | --------------------------------------------------------- |
| `QueueThrowable`                | the contract every Queue throwable implements             |
| `Queue<Subcomponent>Throwable`  | the contract for one subcomponent, such as `Client`       |
| `QueueRuntimeException`         | the abstract base for a failure at run time               |
| `QueueInvalidArgumentException` | the abstract base for a value the component cannot accept |
| `QueueNonRetryableThrowable`    | the marker for a throwable that must not retry            |

## The exceptions

| Exception                                    | Thrown when                                                                | A caller                                             |
| -------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------- |
| `QueueMessageInvalidEnvelopeException`       | a job or an envelope breaks an envelope rule, such as an empty name        | fixes the producer, because a retry fails again      |
| `QueueMessageInvalidAttributeNameException`  | a header name is empty                                                     | fixes the name                                       |
| `QueueMessageInvalidAttributeValueException` | a header value is not a scalar                                             | fixes the value                                      |
| `QueueMessageInvalidPayloadParamException`   | a body value is not a scalar, a null, or a body                            | fixes the value                                      |
| `QueueRoutingInvalidRouteNameException`      | a route name is empty, or a lookup names a route that does not exist       | fixes the name                                       |
| `QueueRoutingNoRouteHandlerException`        | a route names no handler                                                   | names the handler                                    |
| `QueueServerWorkerShutdownException`         | the worker stops before the job completes                                  | throws it, and the job returns with no attempt spent |
| `QueueServerNonRetryableJobException`        | a handler fails in a way that a retry cannot fix                           | throws it, and the job fails at once                 |
| `QueueServerNotConnectedException`           | a polling entry has no connection to its processor                         | configures the entry's connection                    |
| `QueueClientPushFailedException`             | the processor refuses a job at `push`                                      | catches it where it publishes                        |
| `QueueClientSyncJobFailedException`          | a job that `SyncClient` runs ends in `FAIL` or `DEAD_LETTER`               | catches it where it publishes                        |
| `QueueClientRedeliveryNotSupportedException` | `retry` is called on a client whose processor owns redelivery              | lets the processor redeliver the job                 |
| `QueueClientConfigNotFoundException`         | something resolves an in-process client, and the config lacks its contract | implements the client's config contract              |

A job read from the wire reports a bad header or a bad body value as
`QueueMessageInvalidEnvelopeException`, because the producer sent one envelope.

`QueueRoutingNoRouteHandlerException` carries the non-retryable marker. The
collector throws it where the routes are collected. A route built in code with
no handler throws it when the route runs, so the job fails rather than being
acknowledged unhandled.

`SyncClient` runs every job the buffer holds before it throws, and the throwable
names the first job that failed.

## Mark a throwable that must not retry

A throwable carries the **non-retryable marker** where retrying cannot help. A
malformed body and a rejected card are both final, so they fail at once instead
of consuming the attempt budget.

```text
class CardDeclined extends Exception implements QueueNonRetryableThrowable { }
```

```text
static chargeCard(container, route) {
    job = container.getSingleton(JobContract)

    charge = container.getSingleton(PaymentGateway).charge(job.getPayload().get("orderId"))

    if (charge.declined) {
        throw new CardDeclined("The card was declined.")
    }

    return JobResult.ACK
}
```

Warning: catching the component's throwable contract does **not** bound the
catch to the component. The non-retryable marker extends that contract, so a
catch of it also catches an application throwable that carries the marker.
