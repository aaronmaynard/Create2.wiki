# ROS commands to run on Create2

## List

```
/battery/capacity
/battery/charge
/battery/charge_ratio
/battery/charging_state
/battery/current
/battery/temperature
/battery/voltage
/bumper
/check_led
/clean_button
/cmd_vel
/day_button
/debris_led
/define_song
/diagnostics
/dock
/dock_button
/dock_led
/hour_button
/ir_omni
/joint_states
/minute_button
/mode
/odom
/play_song
/power_led
/rosout
/rosout_agg
/set_ascii
/spot_button
/spot_led
/tf
/tf_static
/undock
/wheeldrop
```

## Publish

Template

`rostopic pub [topic] [type] [args]` 

Twist: Moves the Create2 forward slowly

`rostopic pub -r 10 /cmd_vel geometry_msgs/Twist  '{linear:  {x: 0.1, y: 0.0, z: 0.0}, angular: {x: 0.0,y: 0.0,z: 0.0}}'`

PlaySong: Plays a song from an array

`rostopic pub /play_song create_msgs/PlaySong "song: 0"`

Send Message

`rostopic pub /txt_msg std_msgs/String "data: 'Test message'" -1`