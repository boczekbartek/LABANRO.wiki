# Wyliczanie końcówki manipulatora jako rozszerzenie pakietu z lab2

**Instrukcja uruchomienia:**
* skompilowac workspace komendą 

 $ catkin_make
* zasourcować paczki z workspace'a poleceniem 

 $ source devel/setup.bash
* odpalić RVIZa

 $ roslaunch anrobot_description fwd_kinematicsdisplay.launch
* okreslic, czy chcemy wywołać wizualizację wyliczając końcówkę przy pomocy _simple_fwd.cpp_, czy _kdl_fwd.cpp_ za pomocą

 $ rosrun anrobot_description set_param arg,
    gdzie arg: 0 dla kinematyki prostej, 1 dla KDL

**Pliki:**

* _set_param.cpp_

Nasłuchuje na /joint_states, wywołuje węzły wyliczające parametry końcówki za pomocą kinematyki prostej lub kdl oraz publikuje parametry końcówki jako markera.

* _kdl_fwd.cpp_

Węzeł hostuje parametry końcówki używająć biblioteki kdl.

* _simple_fwd.cpp_

Węzeł hostuje parametrt końcówki za pomocą ręcznie wyznaczonych wzorów kinematyki prostej.

* _fwd_kinematicsdisplay.launch_

Uruchamia potrzebne usługi i obrazuje model w RVIZ.


**Schemat komunikacji:**

![](https://raw.githubusercontent.com/boczekbartek/LABANRO/master/anrobot_description/rosgraph.jpg)