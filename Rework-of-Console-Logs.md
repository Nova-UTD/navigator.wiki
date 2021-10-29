## Rework of Console Logs
[Home]

### Overview
Much of our new in-vehicle data visualization will still require the operator to interpret raw output data from various nodes. Our current implementation of output simply outputs all data to the output stream, leading it to be quite difficult to interpret data that matters. With this in mind, it’s imperative that we work on creating a method of passing output along easily, this being by creating a new output topic on our system. All this requires is our output to communicate the relevant data on the console topic, as well as other classification data like node group and name, as well as priority level. All of these would give the operator control to view exactly what is needed. 

### Console Output
An easy way of implementing this would be to use the console reporting mechanism built into ROS, ‘rosout’ (roscpp’s implementation is rosconsole). We can use this with rqt_console to easily display and filter ROS messages, and use this as a stepping stone until we get to our full web-based layout. Possible issues with ROS2, but we’ll have to see. 

### Assigning Tags
With each output from a certain node, we will assign certain tags to these outputs to be filtered in the end console log view. At the moment, the planned tags consist of three status enumerators (debug, warning, error) to handle different types of output, tags for node groups (different vision nodes, behavior nodes, control nodes, etc), and a tag for which individual node created the output. 

Assuming we keep the JSON format, we could also create a unique ID for each transmitted log. For example, a pointcloud object has too many fields to display properly, so being able to take this ID and either expand it or put the ID in a separate view to see the expanded data could be something that we would need to do depending on how the layout turns out. 

### Example
A quick example of this implementation is as below:
Lidar integration has several different possible outputs. Normal outputs run every cycle, and if an error is detected, those show up between normal outputs.
Instead of these directly communicating with the standard output stream, these would be published to the console topic with our aforementioned parameters -- node group, node name, and priority level. 
The operator can cycle through priority levels and node groups, which would allow the operator to see consistent errors, or be able to see specific data easier. 

   [Home]: <Visualization-and-Interfacing-Documentation>
