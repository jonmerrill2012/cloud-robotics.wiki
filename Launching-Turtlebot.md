# Launching (real) Turtlebot with the Cloud Robotics package
#####Set ROS environment variables
Run 
`scripts/ros_master_setup.bash <turtlebot's IP address> <local machine's IP address>` 
for each terminal that will be used.
#####Start Turtlebot
- Launch Turtlebot:
  
  `roslaunch cloud_turtlebot.launch`
- Launch the scan redirect node:
 
     `rosrun cloud_robotics redirect.py`

#####Start the server
- On a remote machine, run:

    `roslaunch cloud_robotics server_turtlebot_amcl.launch` 

###### Diagnostics:
**Option 1**: Automatic computation location switching

- **On Server**: Start iperf:

    `iperf -s`
- **On Robot**: Start network diagnostic node:

    `rosrun cloud_robotics diagnose.py <server ip>`

**Option 2**: Manual computation location switching

- **On either Robot or Server**: Start mockDiagnostic node:

    `rosrun cloud_robotics mockDiagnostics.py`


- To visualize navigation and send nav goals, run:

    `roslaunch turtlebot_rviz_launchers view_navigation.launch --screen`

##Creating a Map
- Start gmapping: 

    `roslaunch cloud_robotics turtlebot_mapping.launch`
- Start RVIZ to visualize mapping: 

    `roslaunch turtlebot_rviz_launchers view_navigation.launch`
- Drive the robot around: 

    `roslaunch turtlebot_teleop keyboard_teleop.launch`
- When the map looks good, save it: 
    
    `rosrun map_server map_saver -f <your map name>`

NOTE: 

This creates two files, `<your map name>.yaml` and `<your map name>.png`

Pass `<your map name>.yaml` to map server when starting the robot.