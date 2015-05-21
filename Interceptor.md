Interceptors are leveraged by providers and are where the message preparation, data transformation, and traffic shaping logic should occur. There are two types of messages: outgoing and incoming. For HTTP, this would be a request followed by a response. For Sockets, outgoing data and incoming data may be related or independent; one does not necessitate the other.

Every provider has a list of associated interceptors, and every message routed through a provider must first go through each interceptor in what we call an **interceptor chain**. Every interceptor then receives, in turn, a context object
with information about the data message and is free to modify or augment the context object, or perform any additional logic as desired. The application of these interceptor chains is achieved via `Future` chaining, allowing each interceptor
to perform asynchronous actions before the chain will continue.

The application of these interceptors is controlled by the [**InterceptorManager**](https://github.com/Workiva/w_service/wiki/InterceptorManager).