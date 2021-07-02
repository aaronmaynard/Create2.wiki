Making a Web Interface

## Install ROS_Bridge

Create pkg
`
ubuntu@gir:~/create_ws/src$ catkin create pkg robot_gui_bridge --catkin-deps rosbridge_server
Creating package "robot_gui_bridge" in "/home/ubuntu/create_ws/src"...
Created file robot_gui_bridge/package.xml
Created file robot_gui_bridge/CMakeLists.txt
Successfully created package files in /home/ubuntu/create_ws/src/robot_gui_bridge.
`
install deps
`
ubuntu@gir:~/create_ws$ rosdep install --from-paths src --ignore-src -r -y
`
build
`
ubuntu@gir:~/create_ws$ cd src
ubuntu@gir:~/create_ws/src$ mkdir /robot_gui_bridge/launch
mkdir: cannot create directory ‘/robot_gui_bridge/launch’: No such file or directory
ubuntu@gir:~/create_ws/src$ mkdir ~/create_ws/src/robot_gui_bridge/launch
ubuntu@gir:~/create_ws/src$ touch ~/create_ws/src/robot_gui_bridge/launch/websocket.launch
ubuntu@gir:~/create_ws/src$ nano ~/create_ws/src/robot_gui_bridge/launch/websocket.launch
ubuntu@gir:~/create_ws/src$ cd ../
ubuntu@gir:~/create_ws$ catkin build
-----------------------------------------------------------
Profile:                     default
Extending:          [cached] /opt/ros/melodic
Workspace:                   /home/ubuntu/create_ws
-----------------------------------------------------------
Build Space:        [exists] /home/ubuntu/create_ws/build
Devel Space:        [exists] /home/ubuntu/create_ws/devel
Install Space:      [unused] /home/ubuntu/create_ws/install
Log Space:          [exists] /home/ubuntu/create_ws/logs
Source Space:       [exists] /home/ubuntu/create_ws/src
DESTDIR:            [unused] None
-----------------------------------------------------------
Devel Space Layout:          linked
Install Space Layout:        None
-----------------------------------------------------------
Additional CMake Args:       None
Additional Make Args:        None
Additional catkin Make Args: None
Internal Make Job Server:    True
Cache Job Environments:      False
-----------------------------------------------------------
Whitelisted Packages:        None
Blacklisted Packages:        None
-----------------------------------------------------------
Workspace configuration appears valid.
-----------------------------------------------------------
[build] Found '6' packages in 0.0 seconds.
[build] Updating package table.
Starting  >>> create_description
Starting  >>> create_msgs
Starting  >>> robot_gui_bridge
Finished  <<< create_description                [ 1.2 seconds ]
Finished  <<< create_msgs                       [ 4.2 seconds ]
Starting  >>> create_driver
Finished  <<< create_driver                     [ 5.5 seconds ]
Starting  >>> create_bringup
Finished  <<< create_bringup                    [ 1.0 seconds ]
Finished  <<< robot_gui_bridge                  [ 19.5 seconds ]
[build] Summary: All 5 packages succeeded!
[build]   Ignored:   1 packages were skipped or are blacklisted.
[build]   Warnings:  None.
[build]   Abandoned: None.
[build]   Failed:    None.
[build] Runtime: 20.8 seconds total.
[build] Note: Workspace packages have changed, please re-source setup files to use them.
ubuntu@gir:~/create_ws$ source devel/setup.bash
`

## Create Webpage
`
ubuntu@gir:~/create_ws$ nano ~/create_ws/src/robot_gui_bridge/gui/gui.html
ubuntu@gir:~/create_ws$ touch ~/create_ws/src/robot_gui_bridge/gui/gui.html
touch: cannot touch '/home/ubuntu/create_ws/src/robot_gui_bridge/gui/gui.html': No such file or directory
ubuntu@gir:~/create_ws$ mkdir ~/create_ws/src/robot_gui_bridge/gui
ubuntu@gir:~/create_ws$ touch ~/create_ws/src/robot_gui_bridge/gui/gui.html
ubuntu@gir:~/create_ws$ nano ~/create_ws/src/robot_gui_bridge/gui/gui.html
`

## install apache2
edit alias conf to point to workspace
`
ubuntu@gir:/etc/apache2$ sudo nano mods-enabled/alias.conf
`
`
        Alias /gui "/home/ubuntu/create_ws/src/robot_gui_bridge/gui"

        <Directory "/home/ubuntu/create_ws/src/robot_gui_bridge/gui">
                Order allow,deny
                Allow from all
                Require all granted
        </Directory>
`
Restart Apache services
`
ubuntu@gir:/etc/apache2$ sudo systemctl restart apache2
`