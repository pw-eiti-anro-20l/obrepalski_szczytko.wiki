URUCHAMIANIE:

w każdej nowej konsoli:

>>cd catkin_ws

>>source devel/setup.bash

w pierwszej konsoli:

>>roslaunch lab_4 robo.launch

w drugiej konsoli:

>>roslaunch lab_4 joint.launch

w trzeciej konsoli:

>>rosservice call...

>>.../jint_control_srv poly/lin Theta1 Theta2 d t

lub 

>>.../oint_control_srv poly/lin x y z roll pitch yaw t

WYNIKI TESTÓW W FOLDERZE TEST