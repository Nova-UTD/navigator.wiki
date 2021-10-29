# Epics:

*     Develop Bridging Communications Protocol
*     Implement Console Logs
*     Implement 3D Map Data
*     Implement CAN Bus Data
*     Implement Node Data
*     Create Layout Design

## Implement Console Logs: 
>     ~ Create rqt_console and
>     ~ Create best method for tagging outputs
>     ~ Work with a single module to develop the best way to stream client logs
>     ~ Create a method to sort tags
>     ~ Ensure no packet loss
>     ~ Latency checking and reporting (in microseconds)
>     ~ Finalize and polish reporting method



## Implement 3D Map Data: 
>     ~ Create react environment for 3D view
>     ~ Implement basic worldview implementation
>     ~ Create virtual camera system
>     ~ Go through different ways of showing streamed pointcloud data into worldview
>     ~ Connect to bridge with low latency
>     ~ Implement way of streaming vector data
>     ~ Go through different ways of showing streamed map data into worldview
>     ~ Implement way of streaming map data
>     ~ Work with perception team to implement classified data into view
>     ~ Work with artists to implement 3D models into classified view

## Implement CAN Bus Data: 
>     ~ Implement topic subscription to nova_can/voltron_can module
>     ~ Display raw CAN bus data with minimal loss and latency
>     ~ Create filtered interpretations for CAN bus data

## Implement Node Data: 
>     ~ Work with each individual team to show how to publish to our messaging system
>     ~ Retrofit each module to work with the new communications protocol
>     ~ Ensure proper tagging of outputs from node
>     ~ Create status enumerators
>     ~ Work with safety team to check status enumerators for each node on a regular basis

## Create Layout Design: 
>     ~ Create new react environment for touchscreen view
>     ~ Create a modular view similar to webviz
>     ~ Implement each module into modular view with the ability to physically scale
>     ~ Implement CAN bus and other necessary data into separate viewport