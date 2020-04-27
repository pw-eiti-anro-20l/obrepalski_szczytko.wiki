ABY POPRAWNIE URUCHOMIĆ:
1) cd catkin_ws
2) source devel/setup.bash
3) roslaunch NONKDL.launch  /  roslaunch KDL.launch  /  roslaunch KDL_and_NONKDL.launch
4) w oknie Rviz wybrać add->RobotModel
5) w oknie Rviz wybrać add->Marker
6) w oknie Rviz wybrać add->Pose
7) UWAGA KONIECZNIE
   Kliknąć w Marker i zmienić Topic na KDL_visual  /  NONKDL_visual
8) UWAGA KONIECZNIE
   Kliknąć w Pose i zmienić Topic na KDL_pose  /  NONKDL_pose
9) dla KDL_and_NONKDL:
   jeszcze raz add -> Marker i Pose, ustawić inne Topic
10) Dla NONKDL Marker jest żółtą sferą
Dla KDL Marker jest fioletowym sześcianem.
11) Dla NONKDL otwiera się dodatkowy terminal z podglądem macierzy na bierząco.
12) w folderze lab_3_GRAPHS znajdują się grafy oraz zrzut ekranu RVIz