# Overview
The global planner/route planner uses map data and the geographic start/end locations to plan the least costly sequence of lanes ("route") to connect them. The underlying implementation is based off of Autoware.Autos [lanelet2_global_planner](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/tree/master/src/planning/lanelet2_global_planner). There are two primary differences: Nova routes may change lanes and also supply a list of viable alternative lanes. Uses [lanelet2 routing](https://github.com/fzi-forschungszentrum-informatik/Lanelet2/tree/master/lanelet2_routing).
# Organization
The global planner currently follows the Autoware pattern of splitting the logic and node packages. These are named `lanelet2_global_planner` and `lanelet2_global_planner_nodes` respectively. The nodes package deals with anything related to Ros2 while the logic package is more abstract. 
# Inputs
Matches the requirements of the original Autoware nodes. 
# Outputs
A new message has been created for this planner. `voltron_msgs::msg::HADMapRoute` is a drop-in replacement for Autoware's version of HADMapRoute and can be imported from the file `voltron_msgs/msg/had_map_route.hpp` (`voltron` will likely change to `nova` in the future). The new HADMapRoute fields are: 
  - `header`: Standard data, metadata like time stamp. 
  - `start_point`: autoware RoutePoint message for start
  - `end_point`: autoware RoutePoint message for end
  - **`segments`**: An ordered array of the lanelets on the route, starting with the first.
  - **`secondary_segments`**: *new* An unordered array of the viable alternative lanelets that remain on the route. Currently these are presented in order of ascending ID, but this is not guaranteed.