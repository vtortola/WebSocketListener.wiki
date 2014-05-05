This is a very simple example of a WebSocket server that just echos whatever input it gets.

#### Installing
[WebSocketListener is available through NuGet](https://www.nuget.org/packages/vtortola.WebSocketListener/)
```
PM> Install-Package vtortola.WebSocketListener
```

#### Setting the service up
To start the server is needed to select an endpoint and optionally add [custom configuration](https://github.com/vtortola/WebSocketListener/wiki/WebSocketListener-options) and [extensions](https://github.com/vtortola/WebSocketListener/wiki/WebSocketListener-Extensions). In this case, a simple WebSocket at port 8005 will do:
```cs
static void Main(string[] args)
{
    CancellationTokenSource cancellation = new CancellationTokenSource();
    
    var endpoint = new IPEndPoint(IPAddress.Any, 8005);
    WebSocketListener server = new WebSocketListener(endpoint);
    var rfc6455 = new vtortola.WebSockets.Rfc6455.WebSocketFactoryRfc6455(server);
    server.Standards.RegisterStandard(rfc6455);
    server.Start();

    Log("Reverse Echo Server started at " + endpoint.ToString());

    var task = AcceptWebSocketClientsAsync(server, cancellation.Token);

    Console.ReadKey(true);
    Log("Server stoping");
    cancellation.Cancel();
    task.Wait();
    Console.ReadKey(true);
}
```

`AcceptWebSocketClientsAsync` is an asynchronous method but it is not being *awaited*, it is executed in the background. We keep the reference to the task to wait for all clients to close before shutdown the process.

#### Processing client requests
Accepting clients must happen inside a loop and wrapped in a `try\catch` to ensure that clients are accepted continuously:
```cs
static async Task AcceptWebSocketClientsAsync(WebSocketListener server, CancellationToken token)
{
    await Task.Yield();
    while (!token.IsCancellationRequested)
    {
        try
        {
            var ws = await server.AcceptWebSocketAsync(token);
            if (ws == null)
                continue; // server stopping

            HandleConnectionAsync(ws, token);
        }
        catch(Exception aex)
        {
            Log("Error Accepting clients: " + aex.GetBaseException().Message);
        }
    }
    Log("Server Stop accepting clients");
}
```

```AcceptWebSocketAsync``` can yield a `null` object if the server is closing down.
```HandleConnectionAsync``` is an asynchronous method that is not awaited. It handles the incoming client in a background thread and allows ```AcceptWebSocketAsync``` to quickly await more clients.

#### Processing input
In this specific case, the server reacts to the incoming input and yields an output, so the right thing to do is to await messages, process (reverse in this case) them and return them.
```cs
static async Task HandleConnectionAsync(WebSocket ws, CancellationToken cancellation)
{
    await Task.Yield();
    try
    {
        while (ws.IsConnected && !cancellation.IsCancellationRequested)
        {
             String msg = await ws.ReadStringAsync(token).ConfigureAwait(false);
             ws.WriteString(msg);
        }
    }
    catch (Exception aex)
    {
        Log("Error Handling connection: " + aex.GetBaseException().Message);
        try { ws.Close(); }
        catch { }
    }
    finally
    {
       ws.Dispose();
    }
}
```
This method just does:
 * awaits a new incoming message.
 * check if it is a text or binary message.
 * sends it back. 

You may like to take a look on the [Rx Chat Server sample](https://github.com/vtortola/WebSocketListener/wiki/Chat-application-using-Reactive-Extennsions-(RX)), a chat server implemented with WebSocketListener and the Reactive Extensions:

![](https://camo.githubusercontent.com/f2c8ef1e82d50e5f2978b56c211d0ff31c00df5a/687474703a2f2f692e696d6775722e636f6d2f4b4963654d694e2e706e67)