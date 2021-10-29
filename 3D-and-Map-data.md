## 3D and Map data
[Home]

### Overview
3D and Map data will be the most difficult portion of the new functionality. With our goal to have live 3D and Map data with minimal overhead, it’s imperative that we use low resource-intensive libraries and build on these. 

### Implementation
The core interface will be developed using react so that we are able to scale this to other possible methods of interfacing or remote devices in the future. This will take longer than embedded scripts but will allow us to create a dynamic user interface that can be adjusted on the fly. This will mean that the creation of reusable React hooks will be necessary, which will also allow us to adjust the interface easily in the future, and fork older hooks if needed for newer features. 

All three-dimensional data will be interpreted using regl-worldview. Worldview is built off WebGL as opposed to OpenGL ES, which allows us to create easily scalable 3D models without any native driver support, and runs with fairly low overhead. Using regl on top of this simplifies WebGL to draw optimized JS code, and it runs on a lower level than other engines that were in candidacy. We also get better error handling and performance through regl, since it automatically uses dynamic code generation and partial evaluation to be extremely lightweight. 

This implementation allows us to interpret our pointcloud and vector data from the 3D and map views easily and map these relative to the car. Map view specifically will need several different layers and filters, but through worldview’s library, we can easily create objects around the target object. Worldview works around a camera system, where it tracks the target object (in this case, our vehicle), and we can control the properties of the said camera to set the position and distance of the camera, as well as offset. 

   [Home]: <Visualization-and-Interfacing-Documentation>
