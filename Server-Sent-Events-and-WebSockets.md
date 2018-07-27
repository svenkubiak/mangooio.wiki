Mappings for Server-Sent Events and WebSockets are also defined in the routes.yaml. As the Server-Sent Event is a uni-directional protocol, it does not have a controller it needs mapping to. You would map a Server-Sent Event as follows

```
- method: SSE
  url: /mysse
```

As a WebSocket comes with a pre-defined interface, you just need to add you implementing class

```
- method: WSS
  url: /mywebsocket
  mapping: MyWebSocketController
```

There might be situations where your Server-Sent Events and/or WebSockets are only available for authenticated users. If this is the case, you can simply add the authentication attribute to your mappings.

```
- method: SSE
  url: /mysse
  authentication: true

- method: WSS
  url: /mywebsocketauth
  mapping: MyWebSocketController
  authentication: true
```

This will require an authentication cookie in the request to the Server-Sent Event or WebSocket, which is based on the [build-in authentication mechanism](https://docs.mangoo.io/custom-authentication.html). If the request does not have such a cookie, the Server-Sent Event or WebSocket connection will be rejected.

Check the page for [Server-Sent Events ](https://docs.mangoo.io/server-sent-events.html) and [WebSocket](https://docs.mangoo.io/websockets.html) on how to handled the SSE and WSS requests.

