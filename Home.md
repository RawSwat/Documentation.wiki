# How to build an Android application using EnableX video API

## How can you integrate EnableX into your application
Building an Android application with embedded real-time communication (referred to as RTC henceforth) requires you to program two components:
* **An application server** that would run as a web service and communicate with the EnableX server via EnableX server APIs.
* **Client application** that would run on client's endpoints and communicate with EnableX signaling server and media server via EnableX client APIs in order to facilitate RTC sessions which are hosted on EnableX platform.

In order to enable the Android application to establish RTC session hosted on EnableX platform, EnableX provides two sets of APIs as mentioned below.
### 1. **Server API**  
These are RESTful APIs called from the developer's application server to communicate with the EnableX server.These APIs are typically used for provisioning connection, requesting a token to start a session and for post-session report generation.

![EnableX server side architecture](https://github.com/RawSwat/Documentation/blob/main/server-api-1.png)
### 2. **Client API**  
Client APIs are called from the Android SDK that runs in the Android application on the mobile. Client APIs are typically responsible for 
* **Connecting** to a Room where the room is a video-enabled virtual meeting space hosted on EnableX platform where the RTC session takes place.
* **Publishing** local stream which enables the user to publish Audio/Video in the room.
* **Subscribing** to a remote stream which enables the participants to receive media stream of other participants in the room.
* **Listening** to the events occurring in the session which could be events related to the room connection or events related to streams within a room.
* **Playing** the stream in a view handler in Mobile SDK which is a customizable UI element.

  

