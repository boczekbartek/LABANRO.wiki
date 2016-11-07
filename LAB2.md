## Instrukcja uruchamiania symulacji z LAB2
* skompilowac workspace komendą `$ catkin_make`;
* zasourcować paczki z workspace'a poleceniem `$ source devel/setup.bash`;
* aby wykonać zamianę z parametrów D-H na URDF należy wykorzystać program [dh_to_urdf.cpp](https://github.com/boczekbartek/LABANRO/blob/master/lab02/src/dh_to_urdf.cpp), który po kompilacji
znajduje się w folderze _devel/lib.lab02_. Uruchomiony bezparametrowo wyliczy URDFa z domyślnych parametrów.
Chcąc policzyć parametry URDF z własnych D-H należy wpisać je w parametrach wywołania programu w następującej kolejności oddzielająć spacją: a1 a2 d3 theta1 theta2;
* powyższy program zwraca na konsolę wyliczone parametry URDF oraz w katalogu [lab02/urdf](https://github.com/boczekbartek/LABANRO/tree/master/lab02/urdf) tworzy plik [xacro_file.xml](https://github.com/boczekbartek/LABANRO/blob/master/lab02/urdf/xacro_file.xml) zawierający gotowe makra do skopiowania do pliku URDF naszego projektu; 
* następnie kopiujemy zawartość pliku [xacro_file.xml](https://github.com/boczekbartek/LABANRO/blob/master/lab02/urdf/xacro_file.xml) do wybranego modelu URDF ([fixed](https://github.com/boczekbartek/LABANRO/blob/master/lab02/urdf/fixedjoints.xacro) (ze stałymi stawami) albo [moving](https://github.com/boczekbartek/LABANRO/blob/master/lab02/urdf/movingjoints.xacro)) (z ruchomymi)
* istnieją 3 możliwe opcji uruchomienia projektu
 1. symulacja szablonu URDF ze stałými stawami -> polecenie` $ roslaunch lab02 fixed.launch`
![.](https://github.com/boczekbartek/LABANRO/blob/master/lab02/media/rosgraphfixed.png)
 2. symulacja szablonu URDF z ruchomymi stawami z możliwością ich poruszania za pomocą suwaków gui -> polecenie `$ roslaunch lab02 moving.launch`
![.](https://github.com/boczekbartek/LABANRO/blob/master/lab02/media/rosgraphmoving.png)
 3. symulacja szablonu URDF z ruchomymi stawami z automatycznym ruchem z pliku [state_publisher.cpp](https://github.com/boczekbartek/LABANRO/blob/master/lab02/src/state_publisher.cpp) -> polecenie `$roslaunch lab02 movingcpp.launch`
![.](https://github.com/boczekbartek/LABANRO/blob/master/lab02/media/rosgraphcpp.png)