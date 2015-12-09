Welcome to the tas1516_car_12 simulation car wiki!

A) to run the basic simulation perform this commands in the terminal with the provided order: <br>
$ roscore <br>
$ roslaunch tas_simulator startSimulation.launch <br>
$ roslaunch tas_simulator startNavigation.launch <br>
 <br>
B) to create a new package use this command: <br>
catkin_create_pkg §§§name of package§§§ §§rospy or roscpp§§ <br>
 <br>
if you use python, you have to give the .py file the correct rights from a terminal with: <br>
$ chmod +x nameOfPyFile.py <br>
<br>
if you use C++ you have to edit the CMakeList.txt within the §§§name of package§§§ folder to contain: <br>
include_directories(include ${catkin_INCLUDE_DIRS}) <br>
add_executable(§§§name of package§§§ subdir/nameOfFile.cpp) <br>
target_link_libraries(talker ${catkin_LIBRARIES}) <br>
<br>
after this you have to run: <br>
$ catkin_make <br>
<br>
C) to run the current setup file/package use: <br>
$ rosrun §§§name of package§§§ §§§name of file§§§ <br>
<br>
D) list the data coming out of e.g. /imu (to run this command, the (A) commands have to be up and running): <br>
$ rostopic echo /imu <br>
<br>
E) to run the car with the turtle_teleop_key (commands (A) have to be up and running) <br>
(for further info "http://wiki.ros.org/turtlesim" or within the git /turtlesim/tutorials/teleop_turtle_key.cpp): <br>
$ rosrun turtlesim turtle_teleop_key turtle1/cmd_vel:=/cmd_vel <br>
 <br>