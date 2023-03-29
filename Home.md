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

## Part Specifications

USB to TTL Serial Cable - [Adafruit](https://www.adafruit.com/product/954)

| Color | Name |
|--|--|
| Red | Vpwr |
| Black | GND |
| White | RX into USB Port |
| Green | TX out of USB Port |

Mini-iRobot DIN Connector Cable 6' - [Adafruit](https://www.adafruit.com/product/2438)

| Color | Pin | Name | Description |
|--|--|--|--|
| Red | 2 | Vpwr | Roomba battery + (unregulated)  |
| Black (thin) | 4 | TXD | 0 – 5V Serial output from Roomba |
| Black (thick)| O | O | Outer shell |
| Green | 5 | BRC | Baud Rate Change |
| Yellow | 6 | GND | Roomba battery ground |
| Orange | 7 | GND | Roomba battery ground |
| Purple | 1   | Vpwr | Roomba battery + (unregulated) |
| Brown | 3 | RXD | 0 – 5V Serial input to Roomba |

iRobot DIN Connector Cable

|Pin|Description|
|--|--|
| 1 | Roomba RXD |
| 2 | Roomba TXT |
| 3 | GND |
| 4 | Roomba PWR |
| 5 | Roomba BRC |
| 6 | Roomba BRC |
| 7 | Roomba PWR |
| 8 | GND |
| 9 | Roomba TXD |
| 10 | Roomba RXD |

![Create2 Cable Pin Out](https://i.imgur.com/CdN4mGK.png)

SPDT Slide Switch - [Adafruit](https://www.adafruit.com/product/805)

| Pin | Name |
|--|--|
| 1 | Power Out |
| 2 | Power In |
| 3 | Power Out |


UBEC SC/SC Converter 5V @ 3A - [Adafruit](https://www.adafruit.com/product/1385)

| Color | Name |
|--|--|
| Red | Vpwr |
| Black | GND|

# Running the robot

`roscore`

`roslaunch create_bringup create_2.launch`

`roslaunch rosbridge_server rosbridge_websocket.launch`

`roslaunch rplidar_ros rplidar.launch`

`roslaunch hector_slam_launch tutorial.launch`

`roslaunch raspicam_node camerav1_1280x720.launch`

Reset Map

`rostopic pub /syscommand std_msgs/String "reset"`

ROS Remote

`ROS_IP=192.168.0.1`

`ROS_MASTER_URI=http://192.168.0.1:11311`