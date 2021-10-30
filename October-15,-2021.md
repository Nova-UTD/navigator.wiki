[*⟵Past week*](https://github.com/Voltron-UTD/navigator/wiki/June-9,-2021) | [*Future week⟶*](https://github.com/Voltron-UTD/navigator/wiki/October-22,-2021)

---
## Overview
We're in the middle of planning Demo 2. Planning is important because it smooths out implementation and testing down the road. We've just finished researching some good approaches to our task, and now we need to design our own components.

## Research notes
- [Behavior Planning and Controls](https://github.com/Voltron-UTD/navigator/wiki/Approaches-to-Behavior-Planning-&-Controls) (Cristian, Jim, Nikhil)
- [Perception](https://github.com/Voltron-UTD/navigator/wiki/Approaches-to-Behavior-Planning-&-Controls) (Kyle, Ragib)
- [Mapping and Processing](https://github.com/Voltron-UTD/navigator/wiki/Approaches-to-Behavior-Planning-&-Controls) (Vishvak)
- [Data Visualization](https://github.com/Voltron-UTD/navigator/wiki/Visualizing-ROS-Data) (Raghav)

(If your notes are missing, please add them)

## Where are we?
We're planning out how the goals of Demo 2 should be met.

Many of you are familiar with the [V Model](https://en.wikipedia.org/wiki/V-Model_(software_development)), which describes the software development process. Here's the V Model:

![V Model figure](https://github.com/Voltron-UTD/navigator/wiki/res/demo2/V-model-15-10-21.png)
###### Figure 1: V Model of software development

I know many of you are eager to get your hands dirty and build this thing, but some clear and thorough planning will really pay off down the road. **The more we plan, the easier our implementation will be.**

We've already finished our requirements generation (see [Success conditions](https://github.com/Voltron-UTD/navigator/wiki/Demo-2-Overview#success-conditions)). We're now in the thick of Architecture Design and Components Design.

Basically, each of you should consider how our ROS nodes should be divided and how each node should function.

![Architecture](https://github.com/Voltron-UTD/navigator/wiki/res/demo2/architecture.png)
###### Figure 2: Target architecture of Demo 2.

## What's next?
Our next meeting (next Friday at 3pm in ECSN 2.110) will be focused on **component design**. Each group should arrive at the meeting with a plan for:
1. What ROS nodes (executables) should be developed, including improvements or replacements to existing nodes
2. The inputs and outputs of each node
3. The internal operation of each node, with as much detail as possible

The result should be design documents from each group, written as Markdown files. For an example of what I'm looking for, see [Autoware's localization design pages](https://autowarefoundation.gitlab.io/autoware.auto/AutowareAuto/autoware-localization-design.html).

***These should take you all four hours*** of the time I expect from you. Divide them into multiple writing/planning sessions if you need to, but if you don't dedicate the required thought and planning to this, it will be obvious. Be sure to make these design documents as thorough as possible.

## Design document divisions
Here's which design documents each group should focus on. You can divide these however you want (so that the Behavior Planning Nodes are split up, for example). Please refer to Fig. 2 above.
- Behavior Planning and Controls
    - Behavior Planning Nodes
    - Control Nodes
    - Route Planner
- Perception
    - Vision Nodes
    - Moving Object Tracker
- Firmware
    - GPS
    - Front Camera
    - Rear Camera
    - Throttle, Brake, and Steering Interfaces
- Software Architecture (Josh)
    - Safety Manager
- Mapping (Vishvak)
    - PCD map publisher
    - Lanelet2 map publisher
    - [Real-time mapper, map stitcher](https://youtu.be/jlAArM_6N-I).

## Tasks
- [ ] Write design documents as Markdown files
- [ ] Send me your top three [name ideas](https://github.com/Voltron-UTD/navigator/wiki/Name-ideas) in each category by Monday at noon
- [ ] Write a brief bio for Dylan by our next meeting (Friday, Oct 22). Refer to his instructions.

## Recap
We're planning how the car should make a loop around campus.

At our next meeting, we will present our design documents, which are detailed plans on how our system components should work. These should be written as Markdown files. You should spend your full time on these.

I'm always here for you if you have questions, so let me know if you'd like me to clarify something. We're doing an *excellent* job-- Don't let up now!

-Will

## Special thanks
Special thank you to Egan, Cristian, and Josh for showing up early on Saturday for on-campus testing :-)
