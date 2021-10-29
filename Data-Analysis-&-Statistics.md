## Data Analysis & Statistics
[Home]

### Overview
Creating a window to see the status and statistics of observed data is something that could help diagnose runtime issues or drops in data transmission. 

### Implementation
To reduce overhead, a data analysis implementation would have to sit at the client receiver and receive all data at first before it is given to the other data modules. Through this, it would filter all events, and provide statistics of the frequency of data per second, the delay between the client and ROS timestamps, and other possible statistics that we could use in the future to debug. 

   [Home]: <Visualization-and-Interfacing-Documentation>
