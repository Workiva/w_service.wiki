The following diagrams should help clarify the interaction between a [**provider**](https://github.com/Workiva/w_service/wiki/2.-Provider) and its [**interceptors**](https://github.com/Workiva/w_service/wiki/3.-Interceptor) during outgoing and incoming messages.

### Outgoing Message Interception

On every outgoing message, the [**InterceptorManager**](https://github.com/Workiva/w_service/wiki/4.-InterceptorManager) will chain together each interceptor's `onOutgoing()` method.

If all interceptors resolve, the message will be dispatched to the transport layer:


![wService outgoing interceptor chain](https://github.com/Workiva/w_service/tree/wiki/images/outgoing-interceptor-chain.png)

If one of the interceptors reject, the InterceptorManager will call each interceptor's `onOutgoingCancelled()` method and the message will not be dispatched to the transport layer:

![wService outgoing interceptor chain with cancellation](https://github.com/Workiva/w_service/tree/wiki/images/outgoing-interceptor-chain-cancelled.png)

### Incoming Message Interception

On every incoming message, the InterceptorManager will chain together each interceptor's `onIncoming()` method.

If all interceptors resolve, the message will be considered finalized and successful:

![wService incoming interceptor chain](https://github.com/Workiva/w_service/tree/wiki/images/incoming-interceptor-chain.png)

If one of the interceptors reject, the InterceptorManager will restart the incoming interceptor chain, but chain each interceptor's `onIncomingRejected()` methods together instead. This allows interceptors to handle rejections if they are capable of doing so. If none of the interceptors can recover from a rejection, the message will be considered finalized, but with an error:

![wService incoming interceptor chain rejected](https://github.com/Workiva/w_service/tree/wiki/images/incoming-interceptor-chain-rejected.png)

If a rejection occurs and one of the interceptors can recover from that error, the InterceptorManager will once again restart the incoming interceptor chain, going back to chaining the standard `onIncoming()` methods. If this recovery fixed the error, then the incoming interceptor chain should resolve completely and the message will be considered finalized and successful:

![wService incoming interceptor chain recovery](https://github.com/Workiva/w_service/tree/wiki/images/incoming-interceptor-chain-recovery.png)

By design, this behavior allows the incoming interceptor chain to flip back and forth between a successful state and a rejected state until either:

- all errors (if any) have been recovered from and the message is finalized in a successful state, or
- not all errors could be recovered from and the message is finalized in a rejected state

However, there is potential for an infinite loop to occur if one interceptor repeatedly rejects while another repeatedly recovers without actually fixing the issue:

![wService incoming interceptor chain loop](https://github.com/Workiva/w_service/tree/wiki/images/incoming-interceptor-loop.png)

To avoid this, the InterceptorManager monitors how many attempts at the incoming interceptor chain have been made and will exit the cycle and reject the message if that number of attempts exceeds a set maximum.

Additionally, this cyclic behavior means that incoming interceptors may be called one time, multiple times, or not at all. This makes it difficult to cleanup state or perform an action exactly one time (like recording an analytic event). For
this reason, an additional method, `onIncomingFinal()`, can be implemented. The InterceptorManager guarantees that this method will be called exactly one time once an incoming message is in a finalized state (whether successful or rejected).
Each interceptor's `onIncomingFinal()` method will be called with the context object and an error (will be null if no rejection occurred), both of which should be treated as immutable objects.