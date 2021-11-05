# Synopsis:



**As many have be unable to get SVL or a simulation instance going yet, I have written a short tutorial on how to do so. Please contact the virtualization engineer if you run into any issues following these instructions.**


***


## Installing and Sourcing Your Workspace:

1. Clone Navigator to your home directory or wherever will be most continent for you. There is an instance of our stack in the share folder but I would not recommend using that one _for now_ as it is outdated.
2. Install Colcon if it has already been installed by using: 
```
sudo apt update
sudo apt install python3-colcon-common-extensions
```
 3. Boost should also already be installed but double check with:
```
sudo apt install libboost-all-dev
```

From here we want to install and build the LGSVL bridge

4.  First run:

```
source /opt/ros/foxy/setup.bash
```

and 

```
sudo apt update
sudo apt install ros-$foxy-lgsvl-bridge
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

1.  First, SVL is known to break sometimes. In the event that when opening the executable, SVL crashes, please let the Virtualization Engineer know.

2. SVL can be started by navigating to the installation in `/home/share/svl` and either executing "simulator" with the console or by double clicking

3. If you have not created an SVL account yet, the window that has now appeared will prompt you to do so. SVL unfortunately will not affiliate you with the rest of the Nova team, so resource sharing is not implemented. This tutorial will be updated if that is ever added to SVL. 

4. It is **_Highly_** recommended that you add "svl" and your "navigator" (or whatever you named the stack when you cloned it) to then sidebar of your file explorer. You will thank yourself for it later.