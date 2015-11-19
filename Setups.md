Welcome to the tas1516_car_12 wiki!

A) to run the basic simulation perform this commands in the terminal with the provided order:
$ roscore
$ roslaunch tas_simulator startSimulation.launch
$ roslaunch tas_simulator startNavigation.launch

B) to create a new package use this command:
catkin_create_pkg §§§name of package§§§ §§rospy or roscpp§§

if you use python, you have to give the .py file the correct rights from a terminal with:
$ chmod +x nameOfPyFile.py

if you use C++ you have to edit the CMakeList.txt within the §§§name of package§§§ folder to contain:
include_directories(include ${catkin_INCLUDE_DIRS})
add_executable(§§§name of package§§§ subdir/nameOfFile.cpp)
target_link_libraries(talker ${catkin_LIBRARIES})

after this you have to run:
$ catkin_make

C) to run the current setup file/package use:
$ rosrun §§§name of package§§§ §§§name of file§§§ 

D) list the data coming out of e.g. /imu (to run this command, the (A) commands have to be up and running):
$ rostopic echo /imu

E) to run the car with the turtle_teleop_key (commands (A) have to be up and running)
(for further info "http://wiki.ros.org/turtlesim" or within the git /turtlesim/tutorials/teleop_turtle_key.cpp):
$ rosrun turtlesim turtle_teleop_key turtle1/cmd_vel:=/cmd_vel
