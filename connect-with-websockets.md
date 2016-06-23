### Shiny and Websockets

Open connection

```
ws = new WebSocket("ws://127.0.0.1:4921/websocket/")
```

and send a message

```
ws.send(JSON.stringify({"method":"update","data":{"mouseclick":{"x":1e5,"y":-0}}}))
```