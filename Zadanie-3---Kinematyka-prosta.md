# Wprowadzenie

***
Naszym zadaniem było napisanie programu rozwiązującego zadanie kinematyki prostej dla manipulatora z laboratorium drugiego.
Zadanie mieliśmy zrealizować na dwa sposoby - rozwiązując problem analitycznie i przy użyciu KDL. 
Obydwa programy miały wyznaczyć pozycję końcówki manipulatora znając tylko zależności między jego członami.

# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab3. Znajdują się w niej 3 pliki launch. Pierwszy (rviz.launch.py) uruchamia program rViz i joint_state_publisher - pozwolą nam one zadać ruch manipulatorowi i zwizualizować położenie końcówki wyznaczone przez programy. Pozostałe dwa (kdl.launch.py , nonkdl.launch.py) uruchamiają odpowiednio dwa programy opisane we wprowadzeniu do zadania.

# Uruchomienie

***
W celu poprawnej kompilacji i działania całej paczki, może ona wymagać instalacji dodatkowych pakietów:
- joint state publisher gui, który można zainstalować poleceniem:

`sudo apt-get install ros-foxy-joint-state-publisher-gui`

- pakiet python mathutils, który można zainstalowac poleceniem:

`pip3 install mathutils`

- kdl, który można zainstalowac poleceniem:

`sudo apt-get install python3-pykdl`


***


W celu uruchomienia programu nalezy pobrać paczkę z repozytorium i skompilować ją poleceniem

`colcon build`

Po dodaniu środowiska do źródeł, należy uruchomić rViz poleceniem

`ros2 launch lab3 rviz.launch.py`

Polecenie uruchomi 2 okna - program rViz i gui do zadawania kąta połączeniom manipulatora.

Następnie możemy uruchomić węzły obliczające położenie końcówki poleceniami

`ros2 launch lab3 nonkdl.launch.py`

i/lub

`ros2 launch lab3 kdl.launch.py`

Obliczana pozycja końcówki będzie na bieżąco wizualizowana w programie rViz. Oznaczenia wyliczonych pozycji w rViz różnią się od siebie, aby można było je odróżnić i porównać.
Możliwe jest dokładne sprawdzenie obliczanych przez programy współrzędnych położenia końcówki uruchamiając w oddzielnym terminalu polecenie

`ros2 topic echo /non_kdl_pose`

lub

`ros2 topic echo /kdl_pose`

w zależności od tego, który węzeł nas interesuje.
# Testy

***
W tej części dokumentacji sprawdzimy poprawność działania programów.
Sprawdziliśmy publikowane przez programy współrzędne dla kilku ustawień manipulatora.
<a href="https://ibb.co/VMtcW70"><img src="https://i.ibb.co/L98XzLD/1.png" alt="1" border="0"></a><br /><a target='_blank' href='https://pl.imgbb.com/'></a><br />

Widzimy w górnym oknie konsoli pozycje obliczoną przez węzeł nonkdl (w rViz odpowiada mu układ dłuższy i węższy). W dolnym oknie zaś, tą wyliczoną przez węzeł kdl (w rViz odpowiada mu układ krótszy i "grubszy").

<a href="https://ibb.co/KD7Kjj4"><img src="https://i.ibb.co/9h2Z99K/2.png" alt="2" border="0"></a>

<a href="https://ibb.co/PQ5F0MS"><img src="https://i.ibb.co/NSLtbr4/3.png" alt="3" border="0"></a>

Widzimy, że we wszystkich przypadkach programy wyznaczają poprawną (i tą samą z pewną dokładnością) pozycje końcówki manipulatora.

Graf węzłów przy uruchomieniu wszystkich plików wygląda następująco:
![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab3/resource/graflab3.png)