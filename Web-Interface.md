To control our robot (which I have named Gir) through the browser we will need to install rosbridge.  Rosbridge provides a JSON API to ROS functionality for non-ROS programs, such as a HTML front end webpage.

## Installing Rosbridge

Firstly we want to create a new package to hold our gui that we will be creating.

```bash
ubuntu@gir:~/create_ws/src$ catkin create pkg robot_gui_bridge --catkin-deps rosbridge_server
```

Next we will install any dependencies

```bash
ubuntu@gir:~/create_ws$ rosdep install --from-paths src --ignore-src -r -y
```

Now we will add a launch file to our package.

```bash
ubuntu@gir:~/create_ws$ mkdir ~/create_ws/src/robot_gui_bridge/launch
ubuntu@gir:~/create_ws$ touch ~/create_ws/src/robot_gui_bridge/launch/websocket.launch
ubuntu@gir:~/create_ws$ sudo nano ~/create_ws/src/robot_gui_bridge/launch/websocket.launch
```

The contents of the file will be as follows:
```xml
<launch>
  <include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch"/>
</launch>
```
Now we build!

```bash
ubuntu@gir:~/create_ws$ catkin build
```

![catkin build](https://i.imgur.com/3njfeFQ.png)

Dont forget to source
```bash
ubuntu@gir:~/create_ws$ source devel/setup.bash
```

## Creating our GUI

Now that we have rosbridge setup, we need to create our gui to interface with ROS.  We will create an index.html file which will be accessable via an apache2 webserver.  Start by creating the index page.

```bash
ubuntu@gir:~/create_ws$ mkdir ~/create_ws/src/robot_gui_bridge/gui
ubuntu@gir:~/create_ws$ touch ~/create_ws/src/robot_gui_bridge/gui/index.html
ubuntu@gir:~/create_ws$ sudo nano ~/create_ws/src/robot_gui_bridge/gui/index.html
```

The contents of the file will be as follows:

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />

<script type="text/javascript" src="http://static.robotwebtools.org/roslibjs/current/roslib.min.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/nipplejs/0.7.3/nipplejs.js"></script>

<script type="text/javascript" type="text/javascript">
  var ros = new ROSLIB.Ros({
    url : 'ws://192.168.1.107:9090'
  });

  ros.on('connection', function() {
    document.getElementById("status").innerHTML = "Connected";
  });

  ros.on('error', function(error) {
    document.getElementById("status").innerHTML = "Error";
  });

  ros.on('close', function() {
    document.getElementById("status").innerHTML = "Closed";
  });
</script>
</head>

<body>
  <h1>Simple ROS User Interface</h1>
  <p>Connection status: <span id="status"></span></p>
  <p>Last /txt_msg received: <span id="msg"></span></p>

  <div id="zone_joystick" style="position: relative;"></div>

  <script>
  // Listener
  var txt_listener = new ROSLIB.Topic({
    ros : ros,
    name : '/txt_msg',
    messageType : 'std_msgs/String'
  });

  txt_listener.subscribe(function(m) {
    document.getElementById("msg").innerHTML = m.data;
    move(1,0);
  });

  // Publisher
  cmd_vel_listener = new ROSLIB.Topic({
    ros : ros,
    name : "/cmd_vel",
    messageType : 'geometry_msgs/Twist'
  });

  move = function (linear, angular) {
    var twist = new ROSLIB.Message({
      linear: {
        x: linear,
        y: 0,
        z: 0
      },
      angular: {
        x: 0,
        y: 0,
        z: angular
      }
    });
    cmd_vel_listener.publish(twist);
  }


  createJoystick = function () {
    var options = {
      zone: document.getElementById('zone_joystick'),
      threshold: 0.1,
      position: { left: 50 + '%' },
      mode: 'static',
      size: 150,
      color: '#000000',
    };
    manager = nipplejs.create(options);

    linear_speed = 0;
    angular_speed = 0;

    self.manager.on('start', function (event, nipple) {
      console.log("Movement start");
    });

    self.manager.on('move', function (event, nipple) {
      console.log("Moving");
    });

    self.manager.on('end', function () {
      console.log("Movement end");
    });


  manager.on('start', function (event, nipple) {
    timer = setInterval(function () {
      move(linear_speed, angular_speed);
    }, 25);
  });


  manager.on('end', function () {
    if (timer) {
      clearInterval(timer);
    }
    self.move(0, 0);
  });


  manager.on('move', function (event, nipple) {
    max_linear = 5.0; // m/s
    max_angular = 2.0; // rad/s
    max_distance = 75.0; // pixels;
    linear_speed = Math.sin(nipple.angle.radian) * max_linear * nipple.distance/max_distance;
    angular_speed = -Math.cos(nipple.angle.radian) * max_angular * nipple.distance/max_distance;
  });
  }
  window.onload = function () {
    createJoystick();
  }
  </script>
</body>
</html>
```


## Install apache2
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
ubuntu@gir:/etc/apache2$ sudo systemctl restart apache2.  We should now be able to control our robot from any computer on the network by accessing `http://<IP>/gui/`

Now use your imagination to create your own dashboard!

![dashboard](https://i.imgur.com/uDNISfo.png)

Continue working with cameras!

https://www.ross-robotics.co.uk/news/ros-web-tutorial-part-2-working-with-cameras

roslaunch my_camera my_camera.launch

rosrun web_video_server web_video_server

http://192.168.86.162:8080/stream_viewer?topic=/image_raw&type=mjpeg&width=300&height=200