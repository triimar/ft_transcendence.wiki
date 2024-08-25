We all have done web_serv here, and you will realize that you can do a lot of things on top of TCP, not only how the frames can be formatted differently, but also how a web server handles incoming connections. In particular, when to close the connection, and what is the subsequent effect? This question, my friend, has been given a lot of answers, including long polling, WebSocket, and other ways. For starter, this would give you some insight: [HTTP short polling vs long polling vs WebSocket vs SSE](https://medium.com/techieahead/http-short-vs-long-polling-vs-websockets-vs-sse-8d9e962b2ba8)

[Websocket specification](https://datatracker.ietf.org/doc/html/rfc6455)

## WebSocket on the backend using ASGI

We need both HTTP connections and WebSocket connections. ASGI defines an architecture of how a server can be written to interact with normal HTTP and other connections that can have a longer lifespan, like WebSocket. HTTP connections are one-off, so their lifespan is between a request and a response. But in WebSocket, its lifespan lasts from when the connection is established, to when the connection disconnects.

[What is ASGI?](https://asgi.readthedocs.io/en/latest/specs/main.html)

[ASGI scope and events](https://asgi.readthedocs.io/en/latest/specs/www.html)

## Channels

Channels is an API that helps you write code that can handle data sent via connections that have longer lifespans, such as WebSocket.

### What is Consumers?

In an HTTP connection, you use Views (they are just functions) to determine how you want to use the request to generate the response:

```python
# In urls.py
urlpatterns = [
    path('', views.example, name='exmaple_view')
]
# In views.py
def example(request)
    return render(request, 'example.html')
```

After a connection in WebSocket is established, the client and server can send data freely in WebSocket Frames. In the ASGI architecture, these WebSocket Frames are seen as Events. A Consumer is like View in HTTP request, but for connections that have longer lifespans like WebSocket. 

```python
# In urls.py
websocket_uripatterns = [
    re_path(r"ws/(?P<room_name>\w+)/$", consumers.ExampleConsumer.as_asgi()),
]
# In consumers.py
from channels.generic.websocket import WebsocketConsumer

class ExampleConsumer(WebsocketConsumer):
    groups = ["broadcast"]

    def connect(self):
        # Called on connection.
        # To accept the connection call:
        self.accept()
        # Or accept the connection and specify a chosen subprotocol.
        # A list of subprotocols specified by the connecting client
        # will be available in self.scope['subprotocols']
        self.accept("subprotocol")
        # To reject the connection, call:
        self.close()

    def receive(self, text_data=None, bytes_data=None):
        # Called with either text_data or bytes_data for each frame
        # You can call:
        self.send(text_data="Hello world!")
        # Or, to send a binary frame:
        self.send(bytes_data="Hello world!")
        # Want to force-close the connection? Call:
        self.close()
        # Or add a custom WebSocket error code!
        self.close(code=4123)

    def disconnect(self, close_code):
        # Called when the socket closes
```

[Channels tutorial](https://channels.readthedocs.io/en/latest/tutorial/part_1.html)

[Channels group](https://coffeebytes.dev/en/django-channels-channel-layers-groups-and-users/)

## WebSocket API on the frontend

[MDN WebSocket Documentation](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)

A conventional HTTP connection can be sent by typing the URL in the browser, or calling `fetch` (usually because you need to send POST request) in javascript:

```javascript
const response = await fetch("https://example.org/post", {
  method: "POST",
  body: JSON.stringify({ username: "example" }),
  headers: {},
});
```

A WebSocket Connection can only be established through JavaScript. It is also quite interesting to see a different protocol other than the well-known `http://` used in the browser, namely `ws://`

```javascript
// Create WebSocket connection.
const socket = new WebSocket("ws://localhost:8080");

// When the socket connection is established, you can do things.
// e.g. Send a string to the server
socket.addEventListener("open", (event) => {
  socket.send("Hello Server!");
});

// This is where you would handle the incoming WebSocket Message
socket.addEventListener("message", (event) => {
  console.log("Message from server ", event.data);
});
```

## Extra links
[Tutuorial: setting up websocket for simple chat](https://channels.readthedocs.io/en/stable/tutorial/part_1.html)