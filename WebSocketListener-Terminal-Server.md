![](http://vtortola.github.io/ng-terminal-emulator/example/content/terminalservercapture.png)

[WebSocketListener Terminal Server source code](//github.com/vtortola/WebSocketListener/tree/master/samples/TerminalServer)

This example application is a terminal server. There is a web application and a console application. The console application acts as backend for the web application. The web application can create command sessions with the backend through the WebSocket connection.

The application is structured in the following way:

 * A web Single Page Application.
  * Is based on [AngularJS](http://www.angularjs.org/).
  * Communicates with the backend using WebSockets.
  * Uses [ng-terminal-emulator](http://vtortola.github.io/ng-terminal-emulator/) to interact with the terminals.

 * A console application that acts as backend.
  * It is based on [MassTransit](http://masstransit-project.com/).
  * Uses WebSocketListener as communication endpoint.
  * Uses `cmd.exe` processes to create command terminal sessions.
  * Uses `System.Management.Automation` to create PowerShell terminal sessions.