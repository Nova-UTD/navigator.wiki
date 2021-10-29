Sends commands to the steering, braking, & throttling actuators. Translates the trajectory path to the goal destination to physical actions.


## Motion Model

- A Kinematic model is suitable for smooth turns & slower speeds
- To keep track of the current state based on the previous state & current control inputs
- Autoware already adopted the bycicle kinematic model, as it offers a nice balance of simplicity & accuracy
- Calculates sate transitions as a funciton of time
- Derive velocity vector components using trig

* Define physical limitations for:
   - Accelerating (throttle) & decelerating (braking)
   - Steering


<br>

## Control Scheme

### Longitudinal component:
- Controlled variables: throttle & brake inputs.
- Governs the velocity, accelration, jerk, & higher derivatives
- Use a PID controller for now (typically the primary choice)

<br>

### Lateral component:
- Controlled variable: steering input
- Govers the steering angle & heading (yaw)

<br>

### Coupled Control
- If coupled, allow the Longitudinal controller to be dominant over the lateral to prevent a large steering angle at high speed.
- The longitudinal is computed independently, influences lateral, & regulates max steering limit inversely proportional to the vehicle speed.

<br>
<br>

## Narrowed Controllers

<br>


| Comparison Metric       | PID Control               | Geometric (Stanley) Control | Model Predictive Control |
|-------------------------|---------------------------|-----------------------------|--------------------------|
| Principle of Operation  | Error Driven (Corrective) | Model Based (Corrective)    | Model Based (Optimal)    |
| Tracking                | Good                      | Very Good                   | Excellent                |
| Robustness              | Very Good                 | Very Good                   | Excellent                |
| Stability               | Very Good                 | Very Good                   | Excellent                |
| Reliability             | Very High                 | Very High                   | Extremely high           |
| Technical Complexity    | Low                       | Low                         | Very high                |
| Computational Overhead  | Low                       | Low                         | Very High                |
| Constraint Satisfaction | Good                      | Good                        | Excellent                |
| Technical Maturity      | Very High                 | High                        | Moderate                 |

<br>
<br>

### Proportional Integral Derivative (PID)
- Most commonly used for longitudinal controlling
- Simplest to implement

<br>

### Stanley Controller for the Lateral Component
- Kinematic geometric controller
- Heading (yaw) error correction
- Cross-Track error correction
   - Ideally avoids larger lateral accelerations (may need to be dampened)
   - The initial error can be high, if the physical vehicle is off to the side away from the waypoints. This cause the vehicle to act erratically at first
- Observers/Clips the steering actuating limits
- Trajectory tracking accuracy --- because it is geometric, it disregards actual system dynamics (e.g. torque). Near-perfect accuracy.
- Great for lateral control under normal driving conditions

*Note: PID was used for the longitudinal component when yielding these results*

<br>

### Model Predictive Control (MPD)
- Best for both normal & rigorous driving conditions
- Can handle multi-input multi-output (can handle both longitudinal & lateral control)
- Constraints can be used for both safety & physical limitations

<br>

- Sample Time
   - If too high, response time will be too slow
   - If too small, responses will be over-reactive
   - Suggested sample time: 5% to 10% of rise time
- Prediction Horizon
   - If too small, the vehicle will lack time to react properly
   - If too high, wasteful effort
- Control Horizon
   - The number of time steps that are *computed by the optimizer*
   - If too short, the optimzer may not return the best possible actions
   - If too long, wasteful effort (only the first couple control actions have a huge impact on the predicted states)
- Weights
   - For prioritizing goals
   - MPC tries to do everything simultaneously, but goals can compete with each other
   - Ex: You can assign higher weight to pose tracking rather than velocity tracking (less important)
- Cost functions can be implemented for both lingitudinal & lateral control. Can penalize.
- Optimization chooses the optimal set of control inputs corresponding to the predicted trajectory with lowest cost (while still considering current state, reference state, & constraints). Developer's choice how to implement.

<br>

- Ways to reduce computational resources, if necessary:
   - Limit the prediction & control horizons
   - Formulate simpler cost functions
   - Use less detailed motion models
   - Set a high tolerance for optimization convergence

<br>

## Inputs & Outputs
- Inputs:
   - Trajectory path

<br>

- Longitudinal Output:
    - Brake commands
    - Throttle commands
- Lateral Output:
    - Steering angle commands

*Note: More inputs & processing nodes will vary on the selected controller & motion model*
