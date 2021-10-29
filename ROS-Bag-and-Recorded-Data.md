## ROS Bag and Recorded Data
[Home]

### Overview
The bag format allows us to store ROS message data easily, and therefore will provide an important tool for us to debug and view testing sessions after the live session. Rosbag are binary data files, and therefore we need to create an interpreter to view these files, as well as enable our encoder in VDE. This means our web visualization tool must be able to run separately from the VDE instance, and will be developed separately. 

### Interpreter
Using the rosbag.js module, we can develop a way of interpreting our ROS data on the client like webviz. We can read the data records for specific topics, and using the framework developed for our live sessions, we can read the same topics and interpret all our topics the same way, the only difference would be the actual ingestion. Because our ingestion is centralized and our individual visualization modules don’t use raw data from the bridge, we can simply switch how we ingest our data, and the rest of the environment would not be affected. 

To interpret our ROS bag data, we would create a rosbag reader from the rosbagjs module, creating a localized Bag instance. We would simply consume the messages from this bag instance using the bag.readMessages method, which would allow us to interpret our topic data directly into our interpreter. 

### Encoder
It seems we already have a rosbag encoder in our VDE environment, so we would just have to enable this, and we’d be able to record all our topic data from our ROS system and output it to a .bag file in the root folder of our instance. 

   [Home]: <Visualization-and-Interfacing-Documentation>
