# Wprowadzenie

***
Naszym zadaniem było napisanie programu interpolującego ruch manipulatora do zadanej mu pozycji. Program miał obliczać trajektorie na dwa sposoby: stosując interpolacje liniową i dowolny inny rodzaj interpolacji. W naszym rozwiązaniu wybraliśmy interpolacje krzywymi sklejanymi (spline).


# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab4. Znajdują się w niej 2 pliki launch. Pierwszy (Jint_rviz.launch.py) uruchamia program rViz i węzeł jint. Udostępnia nam to do użytku serwis wyznaczający ruch manipulatora. Drugi plik (Oint_rviz.launch.py) uruchamia program rviz i węzeł oint, który wyznacza trajektorie obiektu (układu współrzędnych) w przestrzeni konfiguracyjnej.

W skład tego zadania wchodzą jeszcze pliki: "client_jint.py", "client_oint.py", "jint.py", "service_oint.py".

# Uruchomienie

***


W celu uruchomienia programu nalezy pobrać paczkę z repozytorium i skompilować ją poleceniem

`colcon build`

Po dodaniu środowiska do źródeł, należy uruchomić rViz i węzeł jint poleceniem

`ros2 launch lab4 Jint_rviz.launch.py`

Na ekranie pojawi się program rviz z widocznym w nim manipulatorem. Teraz w nowym terminalu, po dodaniu środowiska do źródeł, możemy wydać manipulatorowi polecenie ruchu wpisując:

`ros2 service call /jint_control_srv lab4_srv/srv/Jint "{type: TYP, j1pose: A, j2pose: B, j3pose: C, time: T}"`

gdzie:

TYP - typ interpolacji, dostępne: Linear, Spline. Program uniemożliwi podanie niepoprawnego rodzaju interpolacji

A, B, C - żądane ustawienie stawów manipulatora. Program zna limity stawów i podczas interpolacji nie dopuści do ich przekroczenia

T - czas ruchu. Program uniemożliwi wpisanie niepoprawnego czasu ruchu.

Limity jointów:

1: -3.14; 3.14

2: -1.57; 0

3: -1.57; 1.57



Drugim sposobem użycia ustawienia powyższych parametrów jest komenda:

`ros2 run lab4 client_jint j1pose j2pose j3pose time type`

Gdzie w miejsce nazw parametrów należy stawić odpowiednie wartości.

Węzeł OINT uruchamia się analogicznie:

`ros2 launch lab4 Oint_rviz.launch.py`

Teraz, żeby wywołać ruch należy wpisać jedną z dwóch poniższych komend:

`ros2 run lab4 client_oint x y z roll pitch yaw time type`
zamieniając nazwy parametrów na wartości

`ros2 service call /oint_control_srv lab4_srv/srv/Oint "{ x: A, y: B, z: C, roll: D, pitch: E, yaw: F, time: T ,type: TYP}"`

gdzie:

TYP, T - typ interpolacji, czas ruchu jak powyżej

A, B, C, D, E, F - żądane ustawienie układu: pozycja i orientacja

# Testy
1) Test na rodzaj interpolacji dla Jint:

`ros2 run lab4 client_jint 3 0 1 2 TYP`

`ros2 run lab4 client_jint 0 0 0 2 TYP`

dla TYP = Linear
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/jint_linear.png)
dla TYP = Spline
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/jint_spline.png)

Widać, że trajektoria interpolowana liniowo ma ostrzejsze przebiegi w porównaniu do złagodzonych przebiegów interpolacji spline.

Trajektoria ruchu końcówki dla poleceń:

`ros2 run lab4 client_jint 3 -1 1 2 Spline`

`ros2 run lab4 client_jint 3 0 1 2 Linear`

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/trajektoria_jint.png)

2) Test na rodzaj interpolacji dla Oint:

`ros2 run lab4 client_oint 2 3 4 0.3 1.5 2.6 3 TYP`

`ros2 run lab4 client_oint 0 0 0 0 0 0 3 TYP`


dla TYP = Linear
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/oint_Linear.png)
*niektóre przebiegi są nieliniowe, dlatego że śledzimy kwaterniony zmiennych roll, pitch i yaw, a nie je same


dla TYP = Spline
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/oint_spline.png)

Trajektoria ruchu dla poleceń:

`ros2 run lab4 client_oint 2 -3 4 0.6 1.5 0.6 2 Linear`

`ros2 run lab4 client_oint 0 5 -4 2.6 0 0.6 2 Spline`

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/oint_trajektoria.png)

Graf węzłów dla uruchomionego Jint_rviz.launch.py:
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/jint_graf.png)

Graf węzłów dla uruchomionego Oint_rviz.launch.py:
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab4/resource/oint_graf.png)
***
