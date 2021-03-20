# Installation
## Requirements
- 64-bit machine (probably true)
- Docker and Docker Compose
    - Both can be easily installed [here](https://hub.docker.com/editions/community/docker-ce-desktop-windows/) (Compose is included with Docker for Windows)
    - You'll need to follow instructions in the Docker for Windows app to install WSL and the [WSL system backend](https://docs.docker.com/docker-for-windows/wsl/).
- Git (download [here](https://git-scm.com/download/win), install with defaults settings)

## Installing from prebuilt images
1. Start the Docker for Windows app. This makes the Docker Engine available for our use.
2. Open the Windows Command Prompt by pressing `Start + R` and typing `cmd`.
3. In the command prompt, navigate to a folder where you'd like to put the VDE Git directory. For example, you could create a `voltron` folder under your user's home directory.
4. Clone this repo onto your local machine using `git clone https://github.com/Voltron-UTD/vde.git` in the Command Prompt.
5. Move into the new repo with `cd vde`.
6. Run `start.bat`.  Feel free to examine the contents of this script to see what it does. It's short!

If everything goes well, you should now be inside the VDE container. Congratulations, you're ready to develop! 🎉🎉🎉

## Building VDE yourself
If you don't have a 64-bit computer or you want to modify VDE to suit your needs, you'll need to build VDE on your own.

1. Clone this repo onto your local machine using `git clone https://github.com/Voltron-UTD/vde.git`.
2. Move into the new repo with `cd vde`
3. Give proper executable permissions to our start script with `sudo chmod +x start.sh`.
4. Open `docker-compose.yml` in a text editor and comment out the `image:` line under "base", then uncomment the `build:` line. This tells Compose to look for the VDE image locally instead of pulling the prebuilt image.
5. Build the container using `docker-compose build`. This will take some time, around 15-30 minutes.
6. Enter using `./start.sh`. Feel free to examine the contents of this script to see what it does. It's short!

If everything goes well, you should now be inside the VDE container. Congratulations, you're ready to develop! 🎉🎉🎉

## Rebuilding Autoware.Auto (if you ever need to)
_**Note:** Autoware.Auto is now built automatically when you run `colcon build`. These instructions will simply rebuild it._
1. Are you inside the container? Your terminal will have "docker@..." if you're inside. If not, run `./start.sh`
2. Clone the official Autoware.Auto Git repo using `cd ~ && git clone https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto.git`
3. Move into the Autoware repo using `cd ~/AutowareAuto`
4. Source your ROS installation using `source /opt/ros/foxy/setup.bash` The build **will fail** if you forget this.
5. Finally run `colcon build`. This will take a while to finish.
At this point, your environment setup is complete. More information about building Autoware.Auto can be found [here](https://autowarefoundation.gitlab.io/autoware.auto/AutowareAuto/building.html)

# Notes
- By default, the home directory inside the container is linked to a folder called "vdehome" in the host user's home folder. You'll see this in docker-compose.yml on the line `${HOME}/vdehome:/home/docker/`. This means that any file you place in the home directory will be saved.
- All work done outside of the home directory is erased when you stop the container.
- ***Any files developed in the container should be backed up! You should assume that files on the vehicle will regularly be cleared!***

