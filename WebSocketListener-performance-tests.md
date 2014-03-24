These tests were aimed to find bottlenecks and/or memory leaks in the application, to ensure that the component does not cause any excessive overhead or block.

### The testing environment
 * Intel Core i7 3720QM, 8 cores, 8Gb RAM, **Windows 7 Professional x64**.
 * Intel Xeon X3430 2.40GHz, 4 core, 5Gb RAM, **Windows 2012 x64**.
 * Linksys WRT54GL used as 100Mbps switch.

The tested application is the [Echo server](https://github.com/vtortola/WebSocketListener/tree/master/samples/EchoServer) included in the samples. It runs on the **Windows 7** box.

The client application is a simple *Console* application that uses `System.Net.WebSockets.ClientWebSocket` to create multiple connections. It sends a `String`, waits for the result, compares and do the same again. It runs in the **Windows 2012** box.

##### ... wait a second... why is a server running as client, and a potential client running as server?
`System.Net.WebSockets.ClientWebSocket` does not work on Windows 7, and I have no short or medium term plans of installing Windows 8 in my laptop. I didn't see the point of writing also a client library.

##### ... also... since 'push' is the most attractive feature of WebSocket, shouldn't this be tested the other way around? the server send data and the client echoing it? 
It doesn't really matter. The idea let the server do the minimal possible job in order to measure correctly the component behaviour.

## 1Kb Messages and 4000 concurrent clients
These test are one hour run using 4000 clients sending messages of 1024 bytes length. The amount of data took almost the 100% of my 100Mbps bandwidth:

![](http://i.imgur.com/Bx3ZpRL.png)

### WS://

![](http://i.imgur.com/L0UlMw0.png)

### WSS:// 

![](http://i.imgur.com/f16LgZX.png)