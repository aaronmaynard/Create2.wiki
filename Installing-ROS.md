## Installing ROS Melodic

Our first step is to update our sources list so with can download ROS packages from packages.ros.org.

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

Next we will set up our keys for proper verification. 

`curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -`

Next, make sure our Debian package index is up-to-date.

`sudo apt update`

As we will be running ROS from a Raspberry Pi, and likely communicating headless, we will be installing ROS-Base (Bare Bones).  This version does not include any GUI tools, but additional packages can be downloaded later.

`sudo apt install ros-melodic-ros-base`

To find available packages to install, use the following commands.

`apt search ros-melodic`
`sudo apt install ros-melodic-PACKAGE`

### Environment Setup

To change the environment to ROS Melodic, we will add the setup.bash to source.  To have the ROS environment variables automatically added to our bash sessions, we can add this to our /.bashrc as well.

`source /opt/ros/melodic/setup.bash`
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
``` 

### Install Build Dependencies

We have everything we need to run ROS core, but to add workspaces builds we will need to install some tools.

`sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential python-catkin-tools`

Next is to initialize rosdep, which enables us to easily install system dependencies for source we want to compile and is required to run some core components in ROS.

`sudo rosdep init`

## Installing ROS driver for Create 2

We are going to be creating a catkin workspace in our home directory.  If you are not in the home directory you can move there by `cd ~`. Make the workspace with the following command.

`mkdir -p create_ws/src`

Navigate to the workspace and initialize catkin.
```
cd create_ws/
catkin init
```

Next we will clone the AutonomyLab create_robot repository.

```
cd src/
git clone https://github.com/autonomylab/create_robot.git
```

Make sure we have our dependencies then begin installation and build.

```
cd ~/create_ws/
rosdep update
rosdep install --from-paths src -i
catkin build
```

![enter image description here](https://i.imgur.com/DL65Kcf.png)

To connect to the iRobot Create2 via USB, we need to make sure this user is in the dialout group.  We will need to logout and log back in for the permission to take affect.

`sudo usermod -a -G dialout $USER`

After compiling from source, we will source the workspace.  For them to be added automatically every time a new shell session is launched we will also add this to our /.bashrc.

```
echo "source ~/create_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
