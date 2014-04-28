These are the changes in the API since version 1.1.1:

* It now supports different WebSocket protocol versions. It is needed to add the protocol support:

```cs
var rfc6455 = new vtortola.WebSockets.Rfc6455.WebSocketFactoryRfc6455(server);
server.Standards.RegisterImplementation(rfc6455);
```

* Message extensions are now appended to the WebSocket implementations, rather than in the listener itself, so it is possible to enable different extensions for each WebSocket implementation.

```cs
var rfc6455 = new vtortola.WebSockets.Rfc6455.WebSocketFactoryRfc6455(server);
rfc6455.MessageExtensions.RegisterExtension(new WebSocketDeflateExtension());
server.Standards.RegisterImplementation(rfc6455);
```

* It now measures latency. If the WebSocket implementation fulfill the contract ```IWebSocketLatencyMeasure``` it exposes a ```Latency``` property that tells the latency of the last ping. ``` WebSocketFactoryRfc6455``` fulfills this contract.

* BufferManager: Now in the [options](https://github.com/vtortola/WebSocketListener/wiki/WebSocketListener-options), it is possible to pass a [BufferManager](http://msdn.microsoft.com/en-us/library/system.servicemodel.channels.buffermanager.aspx) object, that will be used to instantiate the ```Byte[]``` each WebSocket uses.