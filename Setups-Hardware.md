Welcome to the tas1516_car_12 real car wiki!<br>

A) to start the basic car hardware perform this commands in the terminal with the provided order: <br>
$ roslaunch tas hardware.launch <br>
$ roslaunch tas odom.launch <br>
$ roslaunch tas movebase.launch <br>

B) bag files<br>
to record a bag file use: <br>
$ rosback record theFirstTopic theSecondTopic theThirdTopic<br>

to play back a recoded bag file use: <br>
$ rosback play fileName.bag<br>

to play back a recoded bag file to a specific topic use: <br>
$ rosback play fileName.bag --topics theTopicYouWant<br>


C) 