# Simulating Turtlebot with the Cloud Robotics AMCL
#### Start Turtlebot, Gazebo, and AMCL
Run `roslaunch cloud_robotics sim_turtlebot_nav.launch`

In a new terminal, run:
`roslaunch cloud_robotics server_turtlebot_amcl.launch`
This launches another instance of AMCL.

In another new terminal, run:
`rosrun cloud_robotics master.py`

####To simulate switching computation locations, run:
`rosrun cloud_robotics mockDiagnostics.py`

####Or, use the diagnostics tool
Run:
`iperf -s`

and
    `rosrun cloud_robotics diagnose.py`  

View navigation and send nav goals through RVIZ:
`roslaunch turtlebot_rviz_launchers view_navigation.launch --screen`