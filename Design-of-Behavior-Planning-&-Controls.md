## Description

### Overview

![Node organization chart](https://raw.githubusercontent.com/Nova-UTD/navigator/master/res/Design-of-Behavior-Planning-%26-Controls-Flowchart.png)

The behavior and controls nodes are responsible for deciding how the car should get to the goal position. This decision process is split into several parts:

* **[Route Planner](https://github.com/Voltron-UTD/navigator/wiki/Route-Planner-Design---Demo-2) (Global Planner):** Designates the sequence of roads to travel and gives those to the decision maker. The behavior planner also needs to know acceptable lane changes; the route planner must supply these as well. 

  * This is the highest level of planning. Think of it on the level of Google Maps giving you directions while you’re driving

* **[Behavior Planner](https://github.com/Voltron-UTD/navigator/wiki/Behavior-Planner):** Based on the route, perception data, and costs (comfort and safety) of previous paths, make decisions of current behavior and use that decision to designate a goal pose (including velocity) at a certain horizon.

  * This is what causes the car to stop at stop signs, yield at intersections, yield to pedestrians at crosswalks, etc.

* **[Path Planner](https://github.com/Voltron-UTD/navigator/wiki/Path-Planner-(Lane-Planner)) (Lane Planner):** Based on perception data and car dynamics, plan immediate physical trajectory. It generates a position trajectory, which it then assigns velocity to based on the target velocity, car acceleration, and curvature (safety). If the best cost is over a threshold, talk to the safety manager. Outputs path with lowest cost to Controls. 

* **[Controls](https://github.com/Voltron-UTD/navigator/wiki/Controller-Design):** uses the path and goal position/velocity selected by the behavior planner to send commands to the steering interface and the throttle & brake interface.

  * Having generated the path of trajectory, the controller will issue proper commands to the vehicle for steering & braking/throttling.