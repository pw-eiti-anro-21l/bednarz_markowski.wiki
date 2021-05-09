# Wprowadzenie

***
Naszym zadaniem było napisanie programu interpolującego ruch manipulatora do zadanej mu pozycji. Program miał obliczać trajektorie na dwa sposoby: stosując interpolacje liniową i dowolny inny rodzaj interpolacji. W naszym rozwiązaniu wybraliśmy interpolacje krzywymi sklejanymi (spline).


# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab4. Znajdują się w niej 2 pliki launch. Pierwszy (Jint_rviz.launch.py) uruchamia program rViz i węzeł jint. Udostępnia nam to do użytku serwis wyznaczający ruch manipulatora. Drugi plik (...) uruchamia program rviz i węzeł oint, który wyznacza trajektorie obiektu (układu współrzędnych) w przestrzeni konfiguracyjnej.

# Uruchomienie

***


W celu uruchomienia programu nalezy pobrać paczkę z repozytorium i skompilować ją poleceniem

`colcon build`

Po dodaniu środowiska do źródeł, należy uruchomić rViz i węzeł jint poleceniem

`ros2 launch lab3 Jint_rviz.launch.py`

Na ekranie pojawi się program rviz z widocznym w nim manipulatorem. Teraz w nowym terminalu, po dodaniu środowiska do źródeł, możemy wydać manipulatorowi polecenie ruchu wpisując:

`ros2 service call /jint_control_srv lab4_srv/srv/Jint "{type: TYP, j1pose: A, j2pose: B, j3pose: C, time: T}"`

gdzie:

TYP - typ interpolacji, dostępne: Linear, Spline. Program uniemożliwi podanie niepoprawnego rodzaju interpolacji

A, B, C - żądane ustawienie stawów manipulatora. Program zna limity stawów i podczas interpolacji nie dopuści do ich przekroczenia

T - czas ruchu. Program uniemożliwi wpisanie niepoprawnego czasu ruchu.

Drugim sposobem użycia ustawienia powyższych parametrów jest komenda:

`ros2 run lab4 client_jint j1pose j2pose j3pose time type`
Gdzie w miejsce nazw parametrów należy stawić odpowiednie wartośći.

# Testy

***
