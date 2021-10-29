# Global Route Planner Design

## Overview

The global route planner acts as the highest level of navigation planning done by the vehicle. From a graph of lanes, select the lowest-cost route between the current and goal pose. 

## Requirements

 * Determine sequence of lanes to traverse between initial and goal positions
 * Account for routes potentially spanning multiple maps
 * Inform the path planner on what lanes to take

## Design

The Autoware planner may be directly modified or inherited to meet path planner requirements for Demo 2.

A limitation of the original Autoware planner is the routes must be fully contained on a single map, including both endpoints and all lanelets. Modify the Autoware planner so that lanelets from multiple maps may be merged into a single graph before path planning to support the route crossing maps.

Change the path planner to output both the best lane sequence and all adjacent lanes in the same direction found on the same road. This will enable the path planner to know when a lane change can be made while still staying on route. The route for Demo 2 contains few roads where a lane change is possible, so this may be neglected. Calculation of lane changes is supported by Lanelet2. 

Once a lane change has been made, a new best lane sequence can be calculated. 

Cases where the car cannot reach the beginning of the route should be handled, exactly how is dependent on the implementation of the safety system.

## Inputs and Outputs
The lane planner can be built directly off Autoware's [lanelet2_global_planner](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/tree/master/src/planning/lanelet2_global_planner) with modified input/outputs:

 * Inputs: 
    * (**modified**) All relevant binary OSM maps
      * This is changed from the single lanelet map from the original Autoware code
    * (unchanged) Transform tree between global and map coordinates
    * (unchanged) Current or starting pose
    * (unchanged) Goal pose
 * Outputs:
    * (unchanged) The best series of lanelets to take. [HADMapRoute](https://gitlab.com/autowarefoundation/autoware.auto/autoware_auto_msgs/-/blob/master/autoware_auto_msgs/msg/HADMapRoute.idl)
    * (**added**) lanes adjacent to the best route that are acceptable to take in case a lane change is needed (ex. there is an obstacle in the way)
      * Requires new message type, containing a list of [HADMapSegments](https://gitlab.com/autowarefoundation/autoware.auto/autoware_auto_msgs/-/blob/master/autoware_auto_msgs/msg/HADMapSegment.idl) containing lanelet IDs. 
 
## Limitations

Merging maps becomes computationally expensive for large or complex areas. Demo 2 encapsulates a small area, but future versions may need to plan which maps to include before merging, or use some heuristic to limit how many maps must be considered at a time.