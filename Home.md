# How to build an Android application using EnableX video API

## How can you integrate EnableX into your application
Building an Android application with embedded real-time communication (referred to as RTC henceforth) requires you to program two components:
* **An application server** that would run as a web service and communicate with the EnableX server via EnableX server APIs.
* **Client application** that would run on client's endpoints and communicate with EnableX signaling server and media server via EnableX client APIs in order to facilitate RTC sessions which are hosted on EnableX platform.

In order to enable the Android application to establish RTC session hosted on EnableX platform, EnableX provides two sets of APIs as mentioned below.
### 1. **Server API**  
These are RESTful APIs that must be called from the developer's application server to communicate with the EnableX server as they provide the single entry point access to the EnableX services. These APIs are typically used for provisioning connection, requesting a token to start a session and for post-session report generation.

![EnableX server side architecture](https://github.com/RawSwat/Documentation/blob/main/server-api-1.png)
### 2. **Client API**  
Client APIs are called from the Android SDK that runs in the Android application on the mobile. Client APIs are typically responsible for 
* **Connecting** to a Room where the room is a video-enabled virtual meeting space hosted on EnableX platform where the RTC session takes place.
* **Publishing** local stream which enables the user to publish Audio/Video in the room.
* **Subscribing** to a remote stream which enables the participants to receive media stream of other participants in the room.
* **Listening** to the events occurring in the session which could be events related to the room connection or events related to streams within a room.
* **Playing** the stream in a view handler in Mobile SDK which is a customizable UI element.

<img src="https://github.com/RawSwat/Documentation/blob/main/client-API-arch.png" alt="EnableX client side architecture" width="900" height="500"/>

You may now refer to the following detailed steps on how to program your Android application using the above two APIs namely Server RESTful APIs and Client APIs.

### 1.1.  Program application server using EnableX server APIs
**1.1.a API Authentication**  
* Login to EnableX portal.
* Navigate to {Main Menu} Projects / Create New Project.
* After creating project, you shall now receive access credentials via email namely Application ID (APP_ID) and Application key (APP_KEY)
* Each API call is validated via an authentication header which uses Application ID/APP_ID as username and Application Key/APP_KEY as password.
