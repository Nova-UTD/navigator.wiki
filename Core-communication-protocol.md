## Core communication protocol
[Home]

### Core Implementation
The basic communication between our ROS nodes and our backend will be supported by the ros2-web-bridge. With the rclnodejs library, we can use this Node.js library to create a JSON API that will use websockets to deliver real-time communication between the client and server applications (while they’re both connected). Using the rosbridge v2.0 protocol, we can relay regular and status messages, ROS operations and responses between the client and server. In syntax, these are similar to the messaging service in roscpp. << Question: will other team's nodes be able to send messages to the backend? I think a visualization of candidate paths and the target pose from the behavior planner could be cool. --Jim >>

### Encoding and Message Transformation
Creating a lightweight messaging system is very important to keep latency down, and to keep the websocket stream as close to realtime as possible without any dropped data. We’re given some experimental operations from rosbridge for encoding and transformation such as fragmentation of messages for easier reading by the client, compressing PNG files and maps and CBOR encoding for faster compression of large data sets. This would entail creating a CBOR encoder (for most data requests) which would output a binary message instead of a regular JSON string, and the client would have a decoder to convert back to a normal protocol message. 

### Embedded Status Messages
Rosbridge is able to give us status messages for successes and failures of several protocol commands. These statuses are info (successes), warning (possible error), error (invalid request), and none. These would be used in regular operations to indicate loss of data, incorrect data requests and other possible client commands that could result in bad data. 

### User Authentication
User Authentication isn’t too much of an issue for now, but rosbridge allows us to create a user profile for authentication, which would verify the information with rosauth (not tied to ROS, library with rosbridge) to see if the authentication is good or invalid. If good, then proceed to keep the connection. 

### Messaging
ROS messages can be sent using the rosbridge protocol, and can interact with ROS. These both allow us to do familiar ROS functions like advertise/unadvertise, publish, subscribe/unsubscribe and call services straight from the client. Since our rosbridge implementation is a 2-way street, we could use this as a future way to insert data into ROS manually from the web client. 

### Client Interpretation
The client-side of our interface would receive the websocket connection and use the roslibjs to deliver the data to one of the viewports modules. As previously stated, the data would be handled separately on entry, creating a buffer between the frontend interpretation and the data events themselves. Internal data would be fed to frontend interpreters (such as our 3D view, console view, etc) instead of creating through an internal protocol rather than continuing to use the ROS client protocol. 

Listening to the data is fairly simple. Communicating with the rosbridge server only requires a Ros node object (connecting to localhost for now), with the use of an ActionClient to send goals and receive responses from the webserver. The same methodology can be used for receiving video and messages and publishing, subscribing, and performing service calls. 

   [Home]: <Visualization-and-Interfacing-Documentation>
