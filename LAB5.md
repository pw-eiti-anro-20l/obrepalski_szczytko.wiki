# Wiki do labek 5. 

Do uruchomienia programu będą potrzebne **trzy **terminalne w każdym z nich należy rozpocząć od wpisanie i odpalenia dwóch komend:
*  `cd catkin_ws`

* `source devel/setup.bash`

W trakcie procesu automatycznie otworzy się pusty terminal **nie można** go zamykać, na nim będzie wyświetlana informacja czy robot jest w stanie sięgnąć w zadane miejsce.

Odpowiednio w pierwszym, drugim oraz trzecim oknie:

***
### 1
`roslaunch lab_5  robo.launch`

***
### 2
`roslaunch lab_5 joint.launch` **

***
### 3
`rosservice` (potem decyzja, def. niżej)

***
**między punktem 2 i 3:
Należy w rviz add RobotModel
add path:
topic: path

add pose:
topic: oint_rviz

[Znacznik pose pochodzi bezpośrednio od  tematu oint_rviz.
Path pochodzi z tematu path, do którego publikuje węzeł NONKDL_DKIN, który z kolei pobiera dane z tematu joint_states ( czyli ścieżka path pokazuje prawdziwe położenie końcówki robota)]

## Przykłady użycia 

***

oint:
poly/lin x y z roll pitch yaw czas

ocmd:
square/elipse a b x y z krotność

`rosservice call /ocmd_control_srv elipse 0.5 0.2 1.5 0.2 0.3 2`

`rosservice call /ocmd_control_srv square 0.45 0.35 1.75 2 0.3 6`

`rosservice call /oint_control_srv poly 2 0.5 0.5 0 0 0 4`

`rosservice call /oint_control_srv lin 2 2 0.1 0 0 0 2`

***
## Działanie

***
Jeśli zadamy robotowi punkt spoza jego zasięgu to robot będzie "śledził" zadaną pozycję tak długo jak to możliwe, potem zatrzyma się. Przestrzeń operacyjna robota jest pierścieniem (domyślnie wymiary pierścienia to r=1 R=3 h=0.5 )

## Wizualizacja wyników 

***
![](https://github.com/pw-eiti-anro-20l/obrepalski_szczytko/blob/master/l5r4.PNG)
![](https://github.com/pw-eiti-anro-20l/obrepalski_szczytko/blob/master/l5r5.PNG)
![](https://github.com/pw-eiti-anro-20l/obrepalski_szczytko/blob/master/l5r8.PNG)

## Struktura 

***

![](https://github.com/pw-eiti-anro-20l/obrepalski_szczytko/blob/master/rosgraphL5c.png)


***

![](https://github.com/pw-eiti-anro-20l/obrepalski_szczytko/blob/master/rosgraphL5b.png)