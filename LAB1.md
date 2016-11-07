********Welcome to the LABANRO wiki!********
#Zeby odpalić lab02 trzeba:

## 1) skompilowac komendą catkin_make w workspace
## 2) source devel/setup.bash
## 3) zamiana dh -> urdf
wejść w devel/lib/lab02
odpalic ./dh_to_urdf
## 4) model z fixed jointami
roslaunch lab02 fixed.launch
w nowym terminalu: rosrun rviz rviz
## 5) model z ruchomymi jointami
roslaunch lab02 moving.launch
w nowym terminalu: rosrun rviz rviz
w rvizie po lewej w polu global options zamiast map wybrac odom
nastepnie kliknąc add -> RobotModel

 
