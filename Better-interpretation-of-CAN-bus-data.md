## Better interpretation of CAN bus data
[Home]

### Overview
Something that will be imperative going into the future is being able to see data directly from the CAN bus. This includes things like speed, brake/throttle engagement, current gear, blinker status, headlight status, and steering angles. 

### Implementation
We can subscribe to the topics created by our CAN Interface Node (“voltron_can”) module to get raw data from the car’s CAN bus, and display this. This data is (pending further review) isolated from the other ROS nodes, so in the event of a failure, this should remain operational for manual control of the car. This should remain compartmentalized as much as possible to preserve these systems from fault from other node issues. 

   [Home]: <Visualization-and-Interfacing-Documentation>
