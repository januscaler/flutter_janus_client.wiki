# Getting Started
## Introduction
JanusClient is a flutter library/package for building scalable and performant WebRTC applications using [Janus - General purpose WebRTC server
](https://janus.conf.meetecho.com/) as its backend technology. Since this library doesn't implement its own platform-specific APIs for the WebRTC stack and we don't believe in re-inventing the wheels again, it relies on [flutter_webrtc](https://pub.dev/packages/flutter_webrtc) for the entire WebRTC stack for various platforms.
## [API Reference](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/janus_client-library.html)

## Core Idea
This library can be seen as improved version of janus.js the only difference is janus.js uses callbacks for every operations, whereas this library uses Future(Promise in javascript).
Now lets look at all the building blocks of flutter_janus_client application step by step.
### [JanusClient](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusClient-class.html)
This is the primary class in which we can specify various optional behavioural properies of library including the required ones. 
```dart
JanusClient janus= JanusClient(
transport, // required
iceServers,
refreshInterval = 50,
apiSecret,  
isUnifiedPlan = true, 
token,
stringIds = false,  
usePlanB = false,
pollingInterval, 
loggerName = "JanusClient",
maxEvent = 10, 
loggerLevel = Level.ALL, 
withCredentials = false
)
```
as we can see above `JanusClient` requires transport since we make no assumtion of what kind of transport you would like to use that's why we let you decide.
similar to janus.js flutter_janus_client supports two kinds of transport that are as follows:-
1. [RestJanusTransport](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/RestJanusTransport-class.html)
2. [WebSocketJanusTransport](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/WebSocketJanusTransport-class.html)

We prefer to use `WebSocketJanusTransport` as it is faster, so in this guide we will use that only.

```dart
 WebSocketJanusTransport ws = WebSocketJanusTransport(url: 'ws://0.0.0.0:8188');
 JanusClient janus = JanusClient(
        withCredentials: true,
        isUnifiedPlan: true,
        stringIds: false,
        apiSecret: "SecureIt",
        transport: ws
);

```
At this point we have `JanusClient` instance ready to communicate with our janus server, but before we can actually do something on janus server we need to create a new session later on which we will create plugin handle so whole relationship can be described as follows:-

`JanusClient => JanusSession => JanusPlugin`. 
 
Its worth mentioning that we can have multiple sessions on janus instance and similarly we can have multiple plugin handles on Session instance.
 
