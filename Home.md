# Cloud Robotics
Robots largely depend on powerful processors to give them the ability to perform complex computations. Unfortunately, this places a heavy strain on a robot’s battery, which, in turn, reduces the time that a robot may be tested or used in practice. The Cloud Robotics project is testing the viability of ofﬂoading robotics computations to a remote server in order to reduce power consumption.

## How it works
The basic idea is that we are redirecting the robot's laser scans between the robot instance of AMCL and the server instance based on network strength. The main nodes are:
* Our modified version of AMCL which has an additional subscriber to handle state updates, and has its scan topic renamed in launch files. This is run on both the robot and the server.
* The redirection node written in python which intercepts laser scans and forwards them to the appropriate AMCL instance. This is run on the robot.
* The diagnostic node which diagnoses cpu and network to decide which AMCL instance to send laser scans to. This is run on the robot, but requires `iperf` to be run on the server. (This part can be manually controlled by using `mockDiagnostics.py` instead)

To understand more, view the source code and run `rosnode info <node>` on the mentioned nodes.

![TurtleBot](http://s9.postimg.org/aah3joxv3/image.jpg)