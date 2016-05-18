# Launching Physical Turtlebot with the Cloud Robotics package
### Initial Setup
See wiki for dependencies. This must be done on both Robot and Server.

- `mkdir cloud-robotics`
- `cd cloud-robotics`
- `git clone https://github.com/chonny24/cloud-robotics.git`
- `mv cloud-robotics src`
- `cd src`
- `catkin_init_workspace`
- `cd ..`
- `catkin_make`

### ROS Remote Master Set Up
This project relies on ROS multi-machine functionality. We have provided a script to easily configure remote machines. This must be done for each terminal.
###### On Robot:
- navigate to src/cloud-robotics/scripts

- determine ip address: 

    `ifconfig`
- `bash ros_master_setup.bash <robot ip> <robot ip>`

###### On Server:
- navigate to src/cloud-robotics/scripts

- determine ip address: 

    `ifconfig`
- `bash ros_master_setup.bash <robot ip> <server ip>`

### Running the Project
- Source workspace (for each open terminal): 
    
    `source devel/setup.bash`

#####Start Turtlebot
On turtlebot:

- Launch Turtlebot:
  
  `roslaunch cloud_robotics cloud_turtlebot.launch`
- Launch the scan redirect node:
 
     `rosrun cloud_robotics redirect.py`

#####Start the server
On remote machine:

- Start server AMCL:

    `roslaunch cloud_robotics server_turtlebot_amcl.launch`

- To visualize navigation and send nav goals, run:

    `roslaunch turtlebot_rviz_launchers view_navigation.launch --screen`

###### Diagnostics:
**Option 1**: Automatic computation location switching

- **On Server**: Start iperf:

    `iperf -s`
- **On Robot**: Start network diagnostic node:

    `rosrun cloud_robotics diagnose.py <server ip>`

**Option 2**: Manual computation location switching

- **On Server**: Start mockDiagnostic node:

    `rosrun cloud_robotics mockDiagnostics.py`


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