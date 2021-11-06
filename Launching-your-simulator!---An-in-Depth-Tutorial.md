# Synopsis:



**As many have be unable to get SVL or a simulation instance going yet, I have written a short tutorial on how to do so. Please contact the virtualization engineer if you run into any issues following these instructions.**

**_Please read this article in it's entirety before starting. Do not enact these instructions during your first read-through or you will have to restart. Trust me, I am saving you from yourself._**


***


## Installing and Sourcing Your Workspace:

1. Clone Navigator to your home directory or wherever will be most convenient for you. There is an instance of our stack in the share folder but I would not recommend using that one _for now_ as it is outdated.
2. Install Colcon if it hasn’t already been installed by using: 
```
apt update
apt install python3-colcon-common-extensions
```
 3. Boost should also already be installed but double check with:
```
apt install libboost-all-dev
```

From here we want to install and build the LGSVL bridge

4.  First run:

```
source /opt/ros/foxy/setup.bash
```

and 

```
apt update
apt install ros-$foxy-lgsvl-bridge
```

This will source your workspace and install the bridge as well.

It would be best practice here to start a new terminal instance but it is not required:

5. To install the ROS2 LGSVL Bridge, run:

```
 git clone https://github.com/lgsvl/ros2-lgsvl-bridge.git
```

6.  Source once again if you haven't already done so with: 
```
source /opt/ros/foxy/setup.bash
```
7.  Additionally, select the correct branch for our ROS2 distro by using:
```
cd ros2-lgsvl-bridge
git checkout foxy-devel
```
8. Finally, build using this command:
```
colcon build --cmake-args '-DCMAKE_BUILD_TYPE=Release'
```

This is all that should be necessary for setting up the ROS2 Bridge for SVL. I referenced [this](https://www.svlsimulator.com//docs/system-under-test/ros2-bridge/#2.-building-source-code.) document in case something I have written does not work for you.



***


## Creating and Using a Simulation in SVL

### Launching SVL

1.  First, SVL is known to break sometimes. In the event that when opening the executable, SVL crashes, please let the Virtualization Engineer know.

2. SVL can be started by navigating to the installation in `/home/share/svl` and either executing `simulator` with the console or by double clicking.

3. If you have not created an SVL account yet, the window that has now appeared will prompt you to do so. SVL unfortunately will not affiliate you with the rest of the Nova team, so resource sharing is not implemented. This tutorial will be updated if that is ever added to SVL. 

4. It is **_Highly_** recommended that you add `svl` and your `navigator` (or whatever you named the stack when you cloned it) to then sidebar of your file explorer (Bookmark). You will thank yourself for it later.

### Creating Vehicles

5. When you are finished setting up an account with SVL, navigate to the vehicles pane under `Library.` (If it is empty install one or more from the store.) Click into whichever vehicle you would like (repeat steps 5 - 6 for all of your vehicles) and click the transmission icon on the right of the `sensor configurations` label. 

6. Choose `Add new configuration`, name it whatever (I chose NovaSim) and select ROS2 Bridge. Select `Upload Sensor Configuration` on the `Configurator` tab and upload `Nova Sim.json` found in the share folder. This file will be update as the Virtualization Engineer adds more hardware to the vehicle. You can also upload your own. From here choose save.

### Creating Simulations

7.  Navigate to the `Simulations` panel on the far left and select `Add New.` Name your simulation and set cluster to test. Leave all other values default. If you need to change something here, it would be for a really esoteric reason that only you would be able to make sense of. 

8.  Under `Test Case`, Runtime template should be set to `Random Traffic` unless you had a reason similar to the former. You will know if you need to change these values. Choose `Borregas Ave` as the map for now, and whichever vehicle you would like as long as you have set up the configuration for it. Of course, leave all other values default. Choose `Nova Sim` as the configuration (Or something else if you named it something different than what the .json file is titled.)

9.  Autopilot should be set to `Autoware.auto` and leave the `Bridge Connection` value the same. (This is subject to change, tutorial will be updated if this occurs.)

10.  Launch the simulation you created and **Take note/Memorize where the car is on the intersection! This will be important for our 2D Pose Estimate later**


***


## Starting the Simulation:

Congratulations! If you have followed these steps without any problems, we are somehow still not finished. Hooray!
If you have not fallen asleep by now, we are finally reaching the best part of this tutorial. This section will need to be followed **_every_** time that you plan on creating a simulation instance. (So pay attention!)

1. If you a have followed the above steps, disregard this step. Otherwise, it would be best practice now to close all instances of Terminal, SVL, or your web browser. 

2.  Open a terminal instance and run:
```
rviz2
```

This, as I am sure will come as a surprise, opens Rviz. (Wow!)

3.  At this point, select `File` followed by `Open Config` Select `default.rviz` from the share folder. It is recommended that you have your own copy of this as well. 

4.  Rviz will occupy it's own terminal pane, so open another one and issue this command to source the bridge workspace:
```
source /opt/ros/foxy/setup.bash
```

5.  To start the LGSVL Bridge, run:
```
lgsvl_bridge
```

6.  Create yet ANOTHER terminal instance to source our stack by using:
```
cd navigator (or wherever you cloned the stack, it should really be in your home directory.)
source install/setup.bash
```
7.  To launch the stack, issue:
```
ros2 launch main.launch.py
```

8.  Start SVL using the executable from the share folder (/share/svl), choose a simulation, and select "Run Simulation." Do not hit the play button a the bottom yet.

9.  Navigate _back_ to RViz. You should see the pointcloud and lanelet visualized in RViz at this point. If not, log out and start over.
In RViz, choose "2D Pose Estimate" and draw where you believe the car is on the intersection. (You will not know this unless you have looked at the SVL sim you built earlier to gauge where on the intersection the car will be).

10.  Draw the "2D Goal Pose" in the same way you drew the estimate, somewhere else on the map. This is where you would like the car to stop.


To recap, because this is entirely too much:

* Step 1 - Launch Rviz and load a config file
* Step 2 - Launch the Bridge
* Step 3 - Launch the stack
* Step 4 - Draw Estimate
* Step 5 - Draw Goal Pose
* Step 6 - Start Sim
* Step 7 - ?????????
* Step 8 - Profit

11.  The last step is simply to start the simulation. With everything running at this point, it is as easy as hitting the play button at the bottom of the SVL Simulation screen and giving the car a little gas with the up-arrow key. Watch how the car moves in RViz as well as in SVL.


***


# Conclusion:

My final commentary for this tutorial are as follows:

_Please someone for the love of god write a script for this._