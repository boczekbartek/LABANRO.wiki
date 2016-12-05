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

**Pliki:**

* _gen_trajectory.cpp_

**Schemat komunikacji:**