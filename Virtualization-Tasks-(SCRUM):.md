# Epics:

*     - ROS nodes running inside a Docker container aren't visible to applications running on the host
*     - Fix ROS Local/Docker compatibility to use the Docker engine again
*     - Solve ROS TDPS conflict (Concurrent users cannot publish to ROS)
*     - Robust Crash Recovery/Backup system
*     - Dependency Consistency



# Issues:

## Docker Epic:

>     ~ Reconfigure Docker file
>     ~ Rebuild image with different parameters 
>     ~ Research how to make docker container and local programs run on the same network
>     ~ Research virtual/simulated network solutions

## ROS Epic:

>     ~ Reenable PID sharing?
>     ~ Separate networks per user (Simulate separate network configs per instance?) (Unsure if this is even a thing)
>     ~ Nested Docker Swarm approach?

## Crash Recovery/Backup Epic:

>     ~ Configure BIT to snapshot / without needing a user to mount the backup drive while logged in
>     ~ Configure BIT to snapshot / without needing a user account parameter
>     ~ Use something that isn't BIT for a backup system
>     ~ Implement CRK in the extremely unlikely event of full system failure

## Dependency Epic:

>     ~ Freeze current dependencies so we have a list of known compatible versions
>     ~ Update/Test best package versions to use 


## Misc:

>     ~ Enable shared r/w area for all users
>     ~ Identify and eliminate any and all further concurrent user conflicts
>     ~ Optimize inactivity protocols
>     ~ Prioritize user accounts undergoing ML training?
>     ~ Ensure users currently using SSH are *never* booted from the system