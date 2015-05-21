
# Overview of Concepts

`w_service` includes ready to use classes for immediate consumption and is built with extensibility and composability in mind for more customized applications. It makes data transformation and traffic shaping easy by leveraging the interceptor pattern to compose independent pieces of logic into a single workflow for every single service message.

This is accomplished through the use of **Providers**, **Interceptors**, and an **InterceptorManager**.

<br>

## `Provider`

Providers are the entry point for sending and receiving data messages that handle the transport-specific details. For example, an `HttpProvider` would utilize an HTTP transport implementation ([`w_transport`](https://github.com/Workiva/w_transport)) to send HTTP requests and handle their responses, whereas a `SocketProvider` would utilize a WebSocket transport implementation to send and receive data.

_**Note:** It's important to note the difference between a provider, found here in `w_service`, and a transport implementation like those found in [`w_transport`](https://github.com/Workiva/w_transport): Providers don't interact directly with transport protocols to send data, they utilize the transport implementations to do so. In other words, the transport classes provide an abstraction layer over transport protocols like HTTP and WebSocket that the Providers then build on top of in order to deliver more control via more robust APIs._

As a general rule, providers should not be concerned with data transformation or traffic shaping logic; that responsibility is delegated to the **Interceptors** wherever possible.

Providers do not have to be tied to a particular transport protocol - they could be composed of other providers. As an example, a more comprehensive provider may dispatch messages to a `SocketProvider` for primary transport, with a fallback to an `HttpProvider` should failures occur.

<br>

## `Interceptor`

Interceptors are leveraged by providers and are where the message preparation, data transformation, and traffic shaping logic should occur. There are two types of messages: outgoing and incoming. For HTTP, this would be a request followed by a response. For Sockets, outgoing data and incoming data may be related or independent; one does not necessitate the other.

Every provider has a list of associated interceptors, and every message routed through a provider must first go through each interceptor in what we call an **interceptor chain**. Every interceptor then receives, in turn, a context object
with information about the data message and is free to modify or augment the context object, or perform any additional logic as desired. The application of these interceptor chains is achieved via `Future` chaining, allowing each interceptor
to perform asynchronous actions before the chain will continue.

The application of these interceptors is controlled by the **InterceptorManager**.

<br>

## `InterceptorManager`

The logic of an interceptor will likely differ based on whether the message is outgoing or incoming. Additionally, interceptors can either complete or reject at any point, meaning that messages can be in a successful or a rejected state.

It is also important to note that the interceptor chain for outgoing messages differs significantly from the interceptor chain for incoming messages. This is because the client has more control over outgoing messages, whereas unexpected failures
can occur when receiving incoming messages from a server. For example, an interceptor could reject an outgoing message because of malformed configuration or a constraint violation - but that implies that the issue lies in the call to the
provider, which should be fixed by the caller. In that sense, the rejection would be nonrecoverable. On the other hand, an incoming HTTP response from the server with a "500 Internal server error" should cause a rejection. But, in this case, the interceptors could attempt to recover from this potentially transient server error before the provider retries the request.

In order to appropriately handle these various situations, every provider should utilize the `InterceptorManager` to apply the interceptors for every outgoing and every incoming message.

For outgoing messages, the message is considered successful until any interceptor rejects. If an interceptor rejects an outgoing message, it is considered a nonrecoverable error, and is the same as cancelling that message. If, instead, no interceptors reject the outgoing message, then it will be dispatched.

For incoming messages, the message is again considered successful until any interceptor rejects. In this case, however, the rejection is recoverable. The incoming interceptor chain will be restarted, but in a rejected state. If any interceptors recover the incoming message from this rejected state, the incoming interceptor chain will be restarted again, back in the successful state. This process continues until all interceptors complete or all interceptors reject.