## Designing a more intuitive layout
[Home]

### Overview
Creating an intuitive layout is important for the general cleanliness of the interface, as well as being able to interpret data more quickly and easily. As seen in Waymo’s design library, much of this is done through having a clean layout that provides only the most useful data. As we’re in a heavy period of testing and development at the moment, it’s important to have a hybrid of these, where we can see an overview of all the data, and be able to see specifics. 

### Implementation
We’ll need to work closely with the classification team and our artists to create a clean view, post-classification so we can see easily what is going on with the car. Obviously, in the event that the operator wants to see the raw pointcloud data, they’ll be able to, but otherwise, we’ll want to keep this as clean as possible.

The webview will all be done through react, as stated previously, and have a focus on cleanliness and modularity. Like webviz (from Cruise), the goal is to create easily interactable visual modules, so the operator can traverse between modular panels easily to see specific data. 

It’ll also be interesting to use audio cues as a way to communicate possible errors and actions to the operator, so this will be a possible way in the future that we de-clutter our main interface. 

   [Home]: <Visualization-and-Interfacing-Documentation>
