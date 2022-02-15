# Synopsis:

***

As SVL is unfortunately being sunsetted, the need for a new simulation platform has arisen. We will keep the current SVL instance on the Quad as a backup, however CARLA will be the only supported simulation medium for Nova from now on.

_Please contact the virtualization engineer if you run into any issues following these instructions._

**It is recommended that you read through the instructions first before attempting to follow along.**


***
# Starting the CARLA simulator:

First, please note that CARLA is mostly terminal driven, whereas SVL was more GUI/Web driven. The tradeoff here is that while SVL is simple and accessible, CARLA is a little more complicated but also incredibly robust. I have attached the official CARLA documentation at the top of this page so that you may get a better idea of what CARLA can do.

With that being said, unlike SVL there is not an executable to run to start the simulation instance, instead you must:

1. Start a new terminal instance. Navigate to CARLA, located in `/opt/carla-simulator`.
2. Issue `./CarlaUE4.sh` to start a new CARLA instance.
3. From here you will start in _spectator view._ You can navigate the city using `WASD` and the mouse. 
4. There are multiple example scripts within the CARLA library you can run by navigating to `PythonAPI\examples` in another terminal window. (I.E. issuing `python3 generate_traffic.py` generates 30 vehicles and a couple pedestrians.) 

***

## Simulating a single vehicle:

Like SVL, CARLA supports simulating a single vehicle in a loaded map. To do this:

1. Start a new CARLA instance and in another terminal window navigate to PythonAPI/examples and run the `manual_control.py` script with `python3 manual_control.py`
2. There will be instructions on how to control the vehicle in the terminal window.
3. CARLA has a lot of neat features when testing single vehicle simulations, such as radar visualization, autopilot, visualization of specific sensors and simulation recording.

***

* The `PythonAPI/util/config.py` file allows for more configuration options. If there are certain config changes you would like to make, please let the virtualization engineer know. See the `config.py` file for options.

***

# CARLA, ROS2, and You:

ROS support for CARLA documentation is extensive. I am dropping it [here](https://carla.readthedocs.io/projects/ros-bridge/en/latest/) for your reference in case you run into any shenanigans.

Like SVL, ROS2 implementation allows for gathering of sensor data as well as object data like transforms, traffic light status, visualization markers, collision and lane invasion. CARLA's ROS2 implementation also allows for some neat things, such as a PCL recorder, used to create point cloud maps from data captured from simulations, as well as custom object spawning.

This also allows us to run Navigator.

***

## Running the ROS Bridge:

1. Similar to SVL, we need RVIZ2 in order to visualize ROS data. Start RVIZ before launching CARLA or the stack by running `rviz2`.
2. CARLA uses its own bridge for ROS2. Start CARLA with `./CarlaUE4.sh` in the CARLA root folder.
3?. (I am unsure if the python path is user dependent, on your first time doing this run the following commands just to be safe:

```
export CARLA_ROOT=/opt/carla-simulator
export PYTHONPATH=$PYTHONPATH:$CARLA_ROOT/PythonAPI/carla/dist/carla-0.9.13-py3.7-linux-x86_64.egg:$CARLA_ROOT/PythonAPI/carla
```
4. Source your workspace using `source ./install/setup.bash` within the CARLA root directory.
_(Note: I had to change a line in bridge.py, `CARLA_VERSION = "0.9.13"` from something else to "0.9.13" to force the bridge to run. This may cause conflicts. If we update CARLA this line will need to be changed too.)_
5. Start the bridge with `ros2 launch carla_ros_bridge carla_ros_bridge.launch.py`.

## Starting the stack:

***

From here we are ready to start the simulation:

1. In another terminal window, navigate to navigator and run `ros2 launch main.launch.py`
2. Navigate back to RViz. You should see the pointcloud and lanelet visualized in RViz at this point. If not, log out and start over. In RViz, choose "2D Pose Estimate" and draw where you believe the car is on the intersection. (You will not know this unless you have looked at the SVL sim you built earlier to gauge where on the intersection the car will be).
3. Draw the "2D Goal Pose" in the same way you drew the estimate, somewhere else on the map. This is where you would like the car to stop.
4.The last step is simply to start the simulation. With everything running at this point, it is as easy as hitting the play button at the bottom of the screen and giving the car a little gas with the up-arrow key. Watch how the car moves in RViz as well as in CARLA.

