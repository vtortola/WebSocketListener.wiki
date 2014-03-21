The Deflate compression extension is a ["per message" extension](https://github.com/vtortola/WebSocketListener/wiki/WebSocketListener-Extensions). It is a prototype and it only uncompress data from the browser but do not compress when sending due some issues I am investigating now.

The WebSocket deflate expects that the deflate context is shared among all messages, improving the compression rate. The main problem is that there is no deflate tool in the .NET framework that allows to compress arbitrary buffers. `DeflateStream` can compress/uncompress a full stream, but not just part of it.   The WebSockets deflate extension compress/uncompress only message content, not headers, and it is also optional even when it has been negotiated. There is a feature called "no context takeover" that should allows to compress the content of each message using a standalone deflate context, and that is what this feature is trying to provide, but it does not work when sending. I am trying to figure out if it is a Google Chrome fault or code fault (Chrome is the only browser that supports WebSocket deflate at the moment).

It is on the `vtortola.WebSockets.Deflate.dll` assembly (shipped separately), and it is called `WebSocketDeflateExtension`. It needs to be added to the `WebSocketListener` before start:

```cs
server.MessageExtensions.RegisterExtension(new WebSocketDeflateExtension());
```
