# Wprowadzenie

***
Naszym zadaniem było napisanie programu rozwiązującego zadanie kinematyki prostej dla manipulatora z laboratorium drugiego.
Zadanie mieliśmy zrealizować na dwa sposoby - rozwiązując problem analitycznie i przy użyciu KDL. 
Obydwa programy miały wyznaczyć pozycję końcówki manipulatora znając tylko zależności między jego członami.

# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab3. Znajdują się w niej 3 (?) pliki launch. Pierwszy (...) uruchamia program rViz i joint_state_publisher - pozwolą nam one zadać ruch manipulatorowi i zwizualizować położenie końcówki wyznaczone przez programy. Pozostałe dwa (... , ...) uruchamiają odpowiednio dwa programy opisane we wprowadzeniu do zadania.

# Uruchomienie

***
W celu uruchomienia programu nalezy pobrać paczkę z repozytorium i skompilować ją poleceniem

`colcon build`

Po dodaniu środowiska do źródeł, należy uruchomić rViz poleceniem

`ros2 launch lab3 ...`

Następnie możemy uruchomić węzły obliczające położenie końcówki poleceniami

`ros2 launch lab3 ...`

i

`ros2 launch lab3 ...`

Obliczana pozycja końcówki będzie na bieżąco wizualizowana w programie rViz, ale możliwe jest dokładne sprawdzenie obliczanych przez programy współrzędnych położenia końcówki uruchamiając w oddzielnym terminalu polecenie

`ros2 topic echo /...`

lub

`ros2 topic echo /...`

# Testy

***
W tej części dokumentacji sprawdzimy poprawność działania programów.