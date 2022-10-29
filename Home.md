# Getting Started
## Introduction
JanusClient is a flutter library/package for building scalable and performant WebRTC applications using [Janus - General purpose WebRTC server
](https://janus.conf.meetecho.com/) as its backend technology. Since this library doesn't implement its own platform-specific APIs for the WebRTC stack and we don't believe in re-inventing the wheels again, it relies on [flutter_webrtc](https://pub.dev/packages/flutter_webrtc) for the entire WebRTC stack for various platforms.
## [API Reference](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/janus_client-library.html)

## Core Idea
This library can be seen as an improved version of janus.js the only difference is janus.js uses callbacks for every operation, whereas this library uses Future(Promise in javascript).
Now let's look at all the building blocks of the flutter_janus_client application step by step.
### [JanusClient](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusClient-class.html)
This is the primary class in which we can specify various optional behavioral properties of the library including the required ones. 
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
as we can see above `JanusClient` requires transport since we make no assumption of what kind of transport you would like to use that's why we let you decide.
similar to janus.js flutter_janus_client supports two kinds of transport that are as follows:-
1. [RestJanusTransport](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/RestJanusTransport-class.html)
2. [WebSocketJanusTransport](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/WebSocketJanusTransport-class.html)

We prefer to use `WebSocketJanusTransport` as it is faster, so in this guide, we will use that only.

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
At this point, we have `JanusClient` instance ready to communicate with our janus server, but before we can actually do something on Janus server we need to create a new session later on which we will create a plugin handle so the whole relationship can be described as follows:-

`JanusClient => JanusSession => JanusPlugin`. 
 
It's worth mentioning that we can have multiple sessions on janus instance and similarly we can have multiple plugin handles on Session instance.

### [JanusSession](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusSession-class.html)
It is a simple class with simple functionality and that is to hold one or more plugin handles that actually communicate with Janus plugins.
```dart
JanusSession session = await janus.createSession();
JanusVideoCallPlugin videoCallPlugin = await session.attach<JanusVideoCallPlugin>();
```
### [JanusPlugin](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin-class.html)
It is the superclass of all Janus plugins, it implements core features and functionalities like `send`,`sendData`, `createOffer`, `createAnswer` etc. In this guide, we will not discuss each and every implementor class like [JanusAudioBridgePlugin](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusAudioBridgePlugin-class.html),[JanusSipPlugin](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusSipPlugin-class.html), etc. examples in the repository are quite informative in itself.
since the most important part of Janus application are plugins so most of the interaction with the Janus server happens through JanusPlugin methods
Now let's look at some important methods and properties of JanusPlugin which are quite extensively used in a `JanusClient` application.

#### [send](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/send.html)({dynamic data, [RTCSessionDescription](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/RTCSessionDescription-class.html)? jsep}) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)
This method is crucial for communicating with Janus Server's APIs it takes in data and optionally jsep for negotiating with webrtc peers

#### [sendData](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/sendData.html)([String](https://api.flutter.dev/flutter/dart-core/String-class.html) message) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<void>
Send a text message on the existing text room using a data channel with the same label as specified during the initDataChannel() method call.

#### [initializeMediaDevices](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/initializeMediaDevices.html)({[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)? useDisplayMediaDevices = false, [Map](https://api.flutter.dev/flutter/dart-core/Map-class.html)<[String](https://api.flutter.dev/flutter/dart-core/String-class.html), dynamic>? mediaConstraints}) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[MediaStream](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/MediaStream-class.html)?>
the method that generates MediaStream from your device camera that will be automatically added to the peer connection instance internally used by the Janus client.

#### [initDataChannel](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/initDataChannel.html)({[RTCDataChannelInit](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/RTCDataChannelInit-class.html)? rtcDataChannelInit}) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<void>
this method Initializes the data channel on the handle's internal peer connection object. It is mainly used for Janus TextRoom but can be used for other plugins with data channel support

#### [handleRemoteJsep](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/handleRemoteJsep.html)([RTCSessionDescription](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/RTCSessionDescription-class.html)? data) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<void>
It allows you to set Remote Description on internal peer connection, Received from janus server.
 

#### Properties
 
[data](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/data.html) ↔ [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html)<[RTCDataChannelMessage](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/RTCDataChannelMessage-class.html)>?

[remoteTrack](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/remoteTrack.html) ↔ [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html)<[RemoteTrack](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/RemoteTrack-class.html)>?

[typedMessages](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/typedMessages.html) ↔ [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html)<[TypedEvent](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/TypedEvent-class.html)<[JanusEvent](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusEvent-class.html)>>?

[webRTCHandle](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/webRTCHandle.html) ↔ [JanusWebRTCHandle](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusWebRTCHandle-class.html)?

[onData](https://flutterjanus.github.io/flutter_janus_client/doc/api/janus_client/JanusPlugin/onData.html) ↔ [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html)<[RTCDataChannelState](https://pub.dev/documentation/webrtc_interface/1.0.8/webrtc_interface/RTCDataChannelState.html)>?

That's it, folks!
We hope this guide helped you understand the core idea of this library and would help you write your next WebRTC application