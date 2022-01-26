Check the file history to see when this was last updates, and add your own updates as needed. Things change frequently on the Jetson.

1. Sometimes Ubuntu will auto-mount the SSD to the wrong location. Just in case, run
```
$ sudo umount /media/main/VoltronMain
$ sudo umount /media/main/VoltronMain1
...
```
Repeat as necessary.

2. Mount our SSD to the right place with `$ sudo mnt /dev/sda1 /home/main/data`

   - Files from the SSD should now be available in `/home/main/data/`. You can check:

```
main@voltron:~$ ls /home/main/data/
99-slabs.rules     home                      root                                          sbin                      zed-dockerzed-config
bags               include                   ros2-foxy-20211013-linux-focal-arm64.tar.bz2  snap                      zed_resources
bin                lib                       rosbag2_2021_10_07-18_46_16                   srv                       zed-ros2-examples
boot               linux_install_release.sh  rosbag2_2021_10_07-18_52_10                   tools                     zed_sdk
doc                lost+found                rosbag2_2021_10_07-18_56_25                   zed.conf                  ZED_SDK_Tegra_JP45_v3.6.1.run
docker             media                     rosbag2_2021_10_07-19_01_47                   zed-config.cmake
etc                navigator                 rosbag2_2021_10_09-08_56_33                   zed-config-version.cmake
firmware           opt                       rosbag2_2021_11_06-21_09_51                   zed-docker
get_python_api.py  README.txt                samples                                       zed-dockerresources
```

3. Reload the Docker daemon to pull from the SSD: `$ sudo systemctl restart docker`


4. Now start our Navigator image, which handles everything but the ZED camera: `$ /home/main/navigator_start.bash`
   - This will start a shell session inside Navigator's Docker container
   - If you didn't restart the Docker daemon above, you'll get an error later on like:
```
main@voltron:~$ ~/navigator_start.bash 
Unable to find image 'wheitman/vde:latest' locally
latest: Pulling from wheitman/vde
Digest: sha256:fcdf9f6e4af3849edfe2825e560fbaae2f5646641b0e9e93aae9fb91b8a5f72f
Status: Downloaded newer image for wheitman/vde:latest
docker: Error response from daemon: layer does not exist.
See 'docker run --help'.
```