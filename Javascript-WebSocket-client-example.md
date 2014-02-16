This standard Javascript code to create a WebSocket client:

 ```Javascript
 var ws = new WebSocket("ws://127.0.0.1:8001", "text");
 ws.onopen = function (event) {
     button.disabled = false;
     text.disabled = false;
     button.addEventListener('click', function () {
         if (text.value)
             ws.send(text.value);
     }, false);
 };

 ws.onmessage = function (event) {
     var node = document.createElement('p');
     node.className = 'log-msg';
     node.textContent = event.data;
     log.appendChild(node);
 }

 ws.onclose = function (event) {
     button.disabled = true;
     text.disabled = true;
 };

 ws.onerror = function (event) {
     console.log(event.data);
 }
 ```