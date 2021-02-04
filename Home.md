# How to build an Android application using EnableX video API  

## Table Of Contents
- [How can you integrate EnableX into your application](https://github.com/RawSwat/Documentation/wiki/Home/_edit#how-can-you-integrate-enablex-into-your-application)  
- [How to incorporate anonymous video call or optional privacy mode feature in your application](https://github.com/RawSwat/Documentation/wiki#how-to-incorporate-anonymous-video-call-or-optional-privacy-mode-feature-in-your-application)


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
Before we proceed to the steps required to program the application server, please note the following API host URL which would be required to call Server REST APIs in each of the steps mentioned below.  
**Sever API Host:** https://api.enablex.io/video/  
**Version Base URL:** https://api.enablex.io/video/v1/  
(The version base URL comprises of server API host URL and version number where the version number// is liable to change after every major version release.)  
**Rooms Route URL:** https://api.enablex.io/video/v1/rooms

**1.1.1. API Authentication**  
* Login to EnableX portal.
* Navigate to {Main Menu} Projects / Create New Project.
* After creating project, you shall now receive access credentials via email namely Application ID (APP_ID) and Application key (APP_KEY)
* Each API call is validated via an authentication header which uses Application ID/APP_ID as username and Application Key/APP_KEY as password.

![authentication diagram](https://github.com/RawSwat/Documentation/blob/main/authentication.png)

In the above example XXXXXX is a base64 encoded string of APP_ID:APP_KEY. 

**1.1.2. Create Room**  
The create room request creates a database entry with a room-id on EnableX platform which is required to carry out CRUD (create, remove, update, and delete) operations on the room.  
* **API Route:** https://api.enablex.io/video/v1/rooms  
* **HTTP Request:** POST

**Request Example**

![create room request](https://github.com/RawSwat/Documentation/blob/main/create_room_request.png)
  
Please note that you can change the "participants:1" if you wish to restrict the video call to one to one where you have one moderator and one participant. 
 
For more details on the Request JSON body payload(key/value pairs) [refer here](https://developer.enablex.io/video-api-v1-6/server-api/rooms-route/#create-room)

**Response JSON**  

![create room response 1](https://github.com/RawSwat/Documentation/blob/main/create_room_response1.png)
![create room response 2](https://github.com/RawSwat/Documentation/blob/main/create_room_response_2.png)


**1.1.3. Create Token**  
Any user who wishes to join an RTC session hosted on EnableX platform must request a token specifying his/her role as either a moderator or a participant. The token is designed to expire if the user fails to join the session within 120 minutes of token creation however a token may be created 15 minutes ahead of the scheduled start time for scheduled meeting rooms.  
* **API Route:** https://api.enablex.io/v1/rooms/{room-id}/tokens
* **HTTP Request:** POST  

**Request Example**  
  
![Create token request image](https://github.com/RawSwat/Documentation/blob/main/create%20token%20request%20%20(1).png)  

For more details on the Request JSON body payload(key/value pairs) [refer here](https://developer.enablex.io/video-api-v1-6/server-api/rooms-route/#create-token)  

**Response JSON**  

![create token response image](https://github.com/RawSwat/Documentation/blob/main/create%20token%20response%20(1).png)  

> You may also utilize a number of other RESTful server APIs to be able to perform CRUD operations on the rooms, access call detail reports (CDR), or gain access to archived data by [referring here](https://developer.enablex.io/video-api-v1-6/server-api/).   

### 1.2. Sample Application Server Program  
You may refer to the steps which provide detailed information right from acquiring SSL certificates to configuring the server to running it [here](https://github.com/EnableX/One-to-One-Video-Chat-Sample-Web-Application/blob/master/README.md).  
[Here is](https://developer.enablex.io/video/sample-code/source-code-for-1-to-1-video-call-application/) a list of sample application server programs in various programming languages (refer to the section Application Server & Client End Point Applications).   

### 1.3. Demo Application Server  
You may also utilize the Demo Application server provided by EnableX in order to try out Sample Applications in a hassle-free manner. All you are needed to do is to configure your application to point to the demo server using your project's credentials (APP_ID and APP_KEY).  
* Demo Server URL: https://demo.enablex.io  
* Pass your Credentials as Custom Header to HTTP Request as:
  * x-app-id: Your Application ID
  * x-app-key: Your Application Key  

### 2.1. Program your client endpoint/android application using EnableX Client APIs  
**2.1.1. Download toolkit for Android SDK v1.8** [here](https://developer.enablex.io/video-api/client-api/android-toolkit/)  
For more details on how to incorporate the SDK in your project, you may refer [here](https://developer.enablex.io/video-api/client-api/android-toolkit/#how-to)  

**2.1.2. Retrieve token from the application server** (received from the server API as mentioned in step 1.1.3 above)  
A sample code snippet to retrieve the Token from the JSON response received by the server.  

![get token from serve code snippet](https://github.com/RawSwat/Documentation/blob/main/get%20token%20from%20server.png)  

**2.1.3 Connect to the “Room” with the token** (received above in step 2.1.2)  
* **Initialize Room**  
  Create a room object of `EnxRoom` Class by calling its Constructor.    

  **Parameters:**   
    `EnxRoomObserver Instance`  
    `EnxStreamObserver Instance`  

  After instantiating `EnxRoom Class`, you need to call `EnxRoom.init()` method as shown below.  

  **Class:** `EnxRoom`  
  **Method:** `public void init( Context context )`  

  ![init code snippet](https://github.com/RawSwat/Documentation/blob/main/initialize%20room%20code.png)  

* **Connect Room**  
  Once the room is initialized you can now connect to the room using `EnxRoom.connect()` method.  

  **Class:** `EnxRoom`  
  **Method:** `public void connect(String Token, JSONObject RoomInfo, JSONObject advanceOptions)`  

  **Parameters:**  
    * `Token`: As received from the Server in steps above which allows access to the room.  
    * `RoomInfo`: Optional. JSON object with reconnection options. JSON keys are as followed.  
      * `allow_reconnect`: Boolean. Default: True. Set true to enable auto-reconnect feature.  
      * `number_of_attempts`: Numeric. Default: 3. Min Value: 1, Max Value: Any (No Limit). Defines the maximum number of times the client 
        endpoint tries to reconnect to the EnableX server.  
      * `timeout_interval`: Numeric value in milliseconds defining the wait time before attempting to reconnect.  
      * `audio_only`: Boolean. Set to True if the user wants to join in anonymous mode/audio only mode.  
    * `Advanced Options`: Optional. JSON object with an array of elements with keys - `id` and `enable`.  
      * `battery_updates`: Boolean. Set to True to enable the auto-battery-update feature.  
      * `notify-video-resolution-change`: Boolean. Set to true to enable the video-resolution-change notification feature.  

  ![connect to room code snippet](https://github.com/RawSwat/Documentation/blob/main/connect%20to%20room.png)
    
    The following **callback functions** would be called based on the success/failure of `connect()` method.  
    
    * `onRoomConnected()`: when client endpoint is connected to the room.  
    * `onRoomError()`: when client endpoint fails to connect to the room.  
    * `onUserConnected()`: notifies all participants when a new user gets connected to the room.  
    * `onActiveTalkerList()`: gives a list of active talkers post onRoomConnected event. [Click here](https://developer.enablex.io/video-api-v1-6/client-api/android-toolkit/basic-functions/#active-talkers) for more details on the active talker list.   

  ![callback_room_code](https://github.com/RawSwat/Documentation/blob/main/callback_room_connect.png)  

* **Join Room**  
  You may alternatively use **join room** which handles all the complexities of initializing, connecting and joining a room.  

  **Class**: `EnxRtc`  
  **Method**: `public EnxStream joinRoom(String Token, JSONObject publishStreamInfo)`  

  **Parameters**:  
  * `Token`: as received through the server API call above.  
  * `publishStreamInfo`: Optional. Holds stream initialization meta information.  

  **Returns**: local stream object `EnxStream`  

  The following **callback functions** would be called based on the success/failure of `join()` method.  
  * `onRoomConnected()`: when client endpoint is connected to the room.  
  * `onRoomError()`: when client endpoint fails to connect to the room.  

  ![join room snippet](https://github.com/RawSwat/Documentation/blob/main/join%20room%20code%20(1).png)  

**2.1.4. Publish stream after connecting/joining the room**  
  You can publish the local stream into the room by calling `enxRoom.publish()` method.  

  **Class**: `EnxRoom`  
  **Method**: `public void publish(EnxStream localStream)`  

  **Parameters**:
* `localStream`: initiated stream object         

The following **callback functions** would be called based on the success/failure of `publish()` method.
* `onPublishedStream()`: informing the publisher(user) that the stream has been published.  
* `onStreamAdded()`: informing other participants in the room that a new stream has been added to the room.  

![publish stream snippet](https://github.com/RawSwat/Documentation/blob/main/publish%20stream%20code.png)  

**2.1.5. Subscribe to remote streams**  
You must subscribe to the media streams of each of the participants in a room individually to be able to receive them by utilizing `EnxRoom.subscribe()` method. This method is called within onStreamAdded() which is invoked after publish() method as explained in step 2.1.4 above. 

**Class**: `EnxRoom`  
**Method**: `public void subscribe(EnxStream remoteStream)`  

**Parameters**:  
* `remoteStream`: the stream object which needs to be subscribed.  

The following **callback functions** would be called based on the success/failure of `subscribe()` method.  
* `onSubscribedStream()`: informing the subscriber(participant) that the stream has been subscribed.  

![subscribe stream snippet](https://github.com/RawSwat/Documentation/blob/main/subscribe%20stream.png)  

**2.1.6. Listen for session events**  
In order for your Android application to be able to listen to any events occurring during the video/audio session, it must implement observer interfaces that have been defined in the EnableX client API as shown below.  

![observer interfaces snippet](https://github.com/RawSwat/Documentation/blob/main/listener%20interfaces.png)  

This will provide access to various listener/callback methods waiting on a certain event. 
Following are a few such listener methods.  

![Listener methods snippet](https://github.com/RawSwat/Documentation/blob/main/listener%20methods.png)  

### 2.2 Sample Android Application with EnableX Android toolkit/SDK  
You can also refer to a sample Android application that utilizes EnableX Android toolkit [here](https://github.com/EnableX/One-to-One-Video-Call-Webrtc-Application-Sample-for-Android). It is recommended to go through the [README file](https://github.com/EnableX/One-to-One-Video-Call-Webrtc-Application-Sample-for-Android/blob/master/README.md) for better understanding.  

## How to incorporate anonymous video call or optional privacy mode feature in your application  
* If you wish to provide an "audio-only" call option then you can set the `audio_only = True` in the RoomInfo parameter to `connect()` method as mentioned in the "Connect Room" section in step 2.1.3 which would enable the user to make/receive audio-only calls.  

* You can also utilize `EnxRoom.setAudioOnlyMode()` method to be able to change to audio-only calls instead of restricting the `connect()` method. This also allows you to toggle between audio-only and audio-video calls.   

  **Class**: `EnxRoom`  
  **Method**: `publish void setAudioOnlyMode(boolean AudioOnly)`  

  **Parameter**: Boolean. True to enable audio-only calls else False.  

  ![audio only mode](https://github.com/RawSwat/Documentation/blob/main/audio%20only%20code.png)  

* If the user wishes to be able to see other participant's video without showing his/her own video then he/she may simply choose to mute the video using `EnxStream.muteSelfVideo()` method.  

  **Class**: `EnxStream`  
  **Methods**: `public void muteSelfVideo( boolean )`  

  **Parameters**: Boolean. True to mute and False to unmute  

  **Callback Functions**:
  * `onRemoteStreamVideoMute()`: informing other participants that the user has muted the video.  
  * `onRemoteStreamVideoUnMute()`: informing other participants that the user has unmuted the video.  
  * `onVideoEvent()`: informing the user whether the video is muted or unmuted.  

  ![mute video snippet](https://github.com/RawSwat/Documentation/blob/main/mute%20video.png)