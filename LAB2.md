Foldery

1. Launch
-dynamic.launch -> uruchamia ruchomą wersję robota 
-static.launch  -> uruchamia nieruchomą wersję robota 

2. scitps
-dh2urdf.py -> program przelicza wartości zdefiniowane w DH do URDF. Pobiera je z dh a zapisuje w urdf

3. urdf
-dynamic.urdf -> manipulator ruchomy (możliwość manewrowania) 
-static.urdf  -> manipulator nieruchomy 

4. yaml
-dh.json ->  tutaj należy wpisać wartości w notacji DH 
-urdf.yaml    -> porametry w notacji URDF

**ODPALANIE**
cd catkin_ws/
source devel/setup.bash
cd src/obrepalski_szczytko/lab_two/
python dh2urdf.py

cd catkin_ws/
roslaunch lab_two dynamic.launch / roslaunch lab_two static.launch

potem należy add->RobotModel-> OK
