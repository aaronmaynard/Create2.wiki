# ROS on Create2

Hi! Welcome to my documentation of the trials and tribulations I may be going through when installing ROS on the iRobot Create2.  Many of the tutorials online have become outdated as versions of Ubuntu and ROS get updated.  I am using **Ubuntu 18.04.5** and **ROS Melodic**. 


## Prerequisites

To follow along with this process you will need:

 - Raspberry Pi Model B
 - USB Type-C power adapter
 - ethernet cable (optional)
 - microSD card with +8GB capacity (I'm using 16GB)
 - microSD-SD adapter (optional)
 - card reader for flashing Ubuntu 18.04 LTS image
 - computer for flashing microSD card
 - imaging software (Raspberry Pi Imager | Balena Etcher)
 - keyboard / monitor + HDMI cable
 - iRobot Create2 programmable robot
 - iRobot Create2 Serial-USB (should be included)

Launch Instances:
```bash
roslaunch create_bringup create_2.launch
roslaunch robot_gui_bridge websocket.launch
```