# Wprowadzenie

***
Naszym zadaniem było napisanie programu rozwiązującego zadanie kinematyki odwrotnej manipulatora. Pozycja końcówki miała być pobierana ze stworzonego w poprzednim zadaniu węzła oint, dla której miały być obliczane ustawienia konkretnych stawów.


# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab5. W ramach rozwiązania zadania przygotowany został 1 plik launch - rviz_IKIN.launch.py. Uruchamia on program RVIZ, a także węzły oint (interpolujący trajektorie końcówki) i ikin (rozwiązujący zadanie kinematyki odwrotnej).

Ważny w zadaniu jest również plik client_oint.py będący bardziej rozbudowaną wersją klienta serwisu z poprzedniego zadania.

# Uruchomienie

***


W celu uruchomienia programu nalezy pobrać paczkę z repozytorium i skompilować ją poleceniem

`colcon build`

Po dodaniu środowiska do źródeł, należy uruchomić rViz i węzeł jint poleceniem

`ros2 launch lab5 rviz_IKIN.launch.py`

Na ekranie pojawi się program rviz z widocznym w nim manipulatorem. Teraz w nowym terminalu, po dodaniu środowiska do źródeł, możemy wydać manipulatorowi polecenie ruchu wpisując:

`ros2 run lab5 client_oint x y z 0 0 0 time type`

Gdzie w miejsce nazw parametrów należy stawić odpowiednie wartości. (w miejsce parametrów opisujących orientacje końcówki są wpisane 0, gdyż nie odgrywa ona żadnej roli w zadaniu)

Przy podawaniu zadanej pozycji końcówki należy pamiętać o tym, że przestrzeń robocza manipulatora jest ograniczona. Węzeł ikin posiada jednak zabezpieczenia powstrzymujące go od obliczania/publikowania nowych pozycji, gdy są one nieosiągalne.
W wypadku wystąpienia pozycji końcówki poza zasięgiem manipulatora, kinematyka odwrotna nie jest liczona. W wypadku, gdy obliczona nowa pozycja stawu przekracza jego limit, nie jest ona publikowana.

Przykładowa poprawna trajektoria:

![](https://i.imgur.com/LTdLVIi.png)

W wypadku zadania pozycji poza zasięgiem manipulatora, nowe pozycje przestaną być obliczane w momencie dojścia do granicy zasięgu:

![](https://i.imgur.com/SoDF9sm.png)

Taka sytuacja jest dodatkowo sygnalizowana błędem w konsoli:

![](https://i.imgur.com/I4AOzdi.png)

Możliwe jest też zadanie trajektorii, która jest nieosiągalna przez ograniczenia stawów manipulatora:

![](https://i.imgur.com/IFdnoBw.png)

W tym wypadku pozycja jest nieosiągalna, gdyż ramie manipulatora nie może zejść niżej.
Takie sytuacje są również sygnalizowane w konsoli:

![](https://i.imgur.com/9O5qGgx.png)

Możliwe jest też zadanie takiej pozycji końcowej, że tylko część pozycji z całej trajektorii będzie nieosiągalna, ale pozycja końcowa będzie osiągalna:

![](https://i.imgur.com/dzbVzo9.png)

W tym wypadku wszystkie pozycje byłyby osiągalne, gdyby limity członu 3, były trochę większe

![](https://i.imgur.com/7yMtuwH.png)

# Ruch po prostokacie i elipsie

ros2 service call /oint_figure_srv lab4_srv/srv/Figure "{figure: Ellipse, param_a: 0.3, param_b: 0.25, time: 10}"
ros2 service call /oint_figure_srv lab4_srv/srv/Figure "{figure: Rectangle, param_a: 0.3, param_b: 0.25, time: 10}"

# Testy
Drugą częścią zadania było przetestowanie systemu zadając mu cykliczny ruch po trajektorii prostokątnej i o kształcie elipsy.
***
