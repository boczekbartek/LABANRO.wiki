# Generatory trajektorii

**Opis:**

Rozwijamy system z poprzedniego laboratorium. Za pomocą interpolacji liniowej tworzymy węzeł interpolujący trajektorię, aby wyznaczyć położenie poszczególnych członów robota.

Dodatkowo ustawiamy znacznik typu pose, wizualizujemy go rvizem.


**Instrukcja uruchomienia:**
* skompilowac workspace komendą 

 $ _catkin_make_
* zasourcować paczki z workspace'a poleceniem 

 $ source devel/setup.bash
* uruchomić symulację za pomocą roslauncha komendą

 $ roslaunch anrobot_description trajectory.launch

* uruchomić marker za pomocą polecenia, podając parametry x y z predkosc

 $ rosrun anrobot_description pose_param_talker

**Pliki:**

* _gen_trajectory.cpp_ - interpolacja liniowa ruchu robota
* _gen_pose.cpp_ - interpolacja ruchu markera 

**Schemat komunikacji:**
![](https://github.com/boczekbartek/LABANRO/blob/master/anrobot_description/rosgraph_lab4.jpg)
