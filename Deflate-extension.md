The Deflate compression extension is a ["per message" extension](https://github.com/vtortola/WebSocketListener/wiki/WebSocketListener-Extensions) that follows the [Compression Extensions for WebSocket draft-ietf-hybi-permessage-compression-17](http://tools.ietf.org/html/draft-ietf-hybi-permessage-compression-17).

This extension **does not support context takeover**, and so it is indicated in the WebSocket negotiation. 
 * **What does that implies?** Messages will be compressed independently, the compression dictionary will not be shared among messages. That yields lower compression rate.
 * **Why is not supported?** The reason is that there is no deflate compression tool in the .NET framework that allows to compress arbitrary buffers. `DeflateStream` can compress/uncompress a full stream, but not just part of it. 
 * **Do I have to do anything?** No. The extension will let the client know that the context takeover is not supported during the websocket negotiation. It should work just fine.

It is on the `vtortola.WebSockets.Deflate.dll` assembly (shipped separately), and it is called `WebSocketDeflateExtension`. It needs to be added to the `WebSocketListener` before start:

```cs
server.MessageExtensions.RegisterExtension(new WebSocketDeflateExtension());
```
