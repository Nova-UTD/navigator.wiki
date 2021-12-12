Here is our timeline:
Sprint  | Dates         | Completed checkpoints
--      | --            | --
1       | 10/29-11/18   | *Laying foundation*
2       | 11/19-12/9    | **A**
3       | 12/10-1/6*   | A
4       | 1/7-1/27      | A, **B**
5w1     | 1/28-2/3      | A, B, **C**
5       | 1/28-2/17     | A, B, C, **D, E**
6       | 2/18-3/10     | A, B, C, D, E, **F**
7       | 3/11-3/31     | A, B, C, D, E, F, **G**
8       | 4/1-4/21      | A, B, C, D, E, F, G, **H**
9       | 4/22-4/29     | *Testing week*

From the [Demo 2 Overview], our checkpoints are:

**A:** Navigator can localize itself along the entire course

**B:** Navigator can generate a correct, sensible path along the entire course (accounting for position, not speed, so only steering is accounted for)

**C:** Navigator can steer itself along the entire course (essentially Demo 1 on a new course)

**D:**  Navigator can generate sensible throttle and brake commands, which are then followed by a human driver

**E:** Throttle and brake linear actuators can receive manual commands, so that the peddles can be teleoperated via a keyboard

**F:** Navigator can control the throttle and brake autonomously, though not correctly
- *Should drive autonomously through at least 80% of the course, by distance.*

**G:** Hail Bopp can control the throttle and brake along the entire course

**H:** Hail Bopp can drive through 100% of the course, safely and smoothly, 3 times consecutively

[Demo 2 Overview]: <Demo-2-Overview>

___

\* This is a 4-week sprint.