Foldery:

1. Launch
    -dynamic.launch -> uruchamia ruchomą wersję robota 
    -static.launch  -> uruchamia nieruchomą wersję robota 
    //serwer parametrów, w tym parametrów "robot_description", które są załadowane z pliku static.urdf lub dynamic.urdf
    //uruchamia node: "robot_state_publisher" , "rviz" i dla wersji ruchomej także: "joint_state_publisher"

2. scitps
    -dh2urdf.py -> program przelicza wartości zdefiniowane w DH do URDF. Pobiera je z dh.json a zapisuje w urdf.yaml

3. urdf
    -dynamic.urdf -> manipulator ruchomy (możliwość manewrowania) 
    -static.urdf  -> manipulator nieruchomy 
    //część danych ładują z pliku: urdf.yaml

4. yaml
    -dh.json ->  tutaj należy wpisać wartości w notacji DH 
    -urdf.yaml    -> porametry w notacji URDF

**ODPALANIE**

    source catkin_ws/devel/setup.bash

    cd .../obrepalski_szczytko/lab_two/scripts

    python dh2urdf.py

    roslaunch lab_two dynamic.launch / roslaunch lab_two static.launch

    w oknie Rviz należy kliknąć: add  ->  RobotModel  -> OK
