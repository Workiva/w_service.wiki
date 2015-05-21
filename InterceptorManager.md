The logic of an interceptor will likely differ based on whether the message is outgoing or incoming. Additionally, interceptors can either complete or reject at any point, meaning that messages can be in a successful or a rejected state.

It is also important to note that the interceptor chain for outgoing messages differs significantly from the interceptor chain for incoming messages. This is because the client has more control over outgoing messages, whereas unexpected failures
can occur when receiving incoming messages from a server. For example, an interceptor could reject an outgoing message because of malformed configuration or a constraint violation - but that implies that the issue lies in the call to the
provider, which should be fixed by the caller. In that sense, the rejection would be nonrecoverable. On the other hand, an incoming HTTP response from the server with a "500 Internal server error" should cause a rejection. But, in this case, the interceptors could attempt to recover from this potentially transient server error before the provider retries the request.

In order to appropriately handle these various situations, every provider should utilize the `InterceptorManager` to apply the interceptors for every outgoing and every incoming message.

For outgoing messages, the message is considered successful until any interceptor rejects. If an interceptor rejects an outgoing message, it is considered a nonrecoverable error, and is the same as cancelling that message. If, instead, no interceptors reject the outgoing message, then it will be dispatched.

For incoming messages, the message is again considered successful until any interceptor rejects. In this case, however, the rejection is recoverable. The incoming interceptor chain will be restarted, but in a rejected state. If any interceptors recover the incoming message from this rejected state, the incoming interceptor chain will be restarted again, back in the successful state. This process continues until all interceptors complete or all interceptors reject.

