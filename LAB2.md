## Instrukcja uruchamiania symulacji z LAB2
* skompilowac workspace komendą catkin_make;
* zasourcować paczki z workspace'a poleceniem "$ source devel/setup.bash";
* aby wykonać zamianę z parametrów D-H na URDF należy wykorzystać program [dh_to_urdf.cpp](https://github.com/boczekbartek/LABANRO/blob/master/lab02/src/dh_to_urdf.cpp), który po kompilacji
znajduje się w folderze devel/lib.lab02. Uruchomiony bezparametrowo wyliczy URDFa z domyślnych parametrów.
Chcąc policzyć parametry URDF z własnych D-H należy wpisać je w parametrach wywołania programu w następującej kolejności oddzielająć spacją: a1 a2 d3 theta1 theta2;
* powyższy program zwraca na konsolę wyliczone parametry URDF oraz w katalogu src/lab02/urdf/ tworzy plik xacro_file.xml zawierający gotowe makra do skopiowania do pliku URDF naszego projektu; 
* 










Zeby odpalić lab02 trzeba:

1) skompilowac komendą catkin_make w workspace
2) source devel/setup.bash
3) zamiana dh -> urdf
wejść w devel/lib/lab02
odpalic ./dh_to_urdf
4) model z fixed jointami
roslaunch lab02 fixed.launch
w nowym terminalu: rosrun rviz rviz
5) model z ruchomymi jointami
roslaunch lab02 moving.launch
w nowym terminalu: rosrun rviz rviz
w rvizie po lewej w polu global options zamiast map wybrac odom
nastepnie kliknąc add -> RobotModel

 
