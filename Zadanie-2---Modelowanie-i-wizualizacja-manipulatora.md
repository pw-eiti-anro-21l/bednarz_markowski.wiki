# Wprowadzenie

***
Naszym zadaniem było wymodelowanie prostego manipulatora opisanego macierzą D-H z wejściówki zajęć laboratoryjnych.
Następnie dany manipulator mieliśmy wprawić w ruch prostym programem, a efekty zaobserwować w programie rViz.

# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab2. Znajdują się w niej 2 pliki launch odpowiadające za uruchomienie programu rViz w 2 konfiguracjach - z robotem ruszającym się ("move.launch.py") i z robotem z zablokowanymi stawami ("zablokowane.launch.py"). Program sterujący ruchami robota nazywa się _joint_state_publisher.py_, a jego plik launch: "joint.launch.py".

# Przeliczenie parametrów macierzy D-H i pliki urdf:

***

Służy do tego program "convertDH.py", znajdujący się w folderze lab2. Uruchamia się go przez polecenie:

`python3 convertDH.py `

Program pobiera dane z tablicy D-H (znajdującej się w pliku DHtab.txt w folderze urdf), wykonuje on odpowiednie przekształcenia danych i ostateczne wyniki zgodne z urdf zapisuje w pliku urdf/parametryDH.yaml.

W folderze urdf znajdują się również pliki:
* parametry.yaml (parametry dodatkowe mówiące o promieniu bazy manipulatora, wielkości członu trzeciego i końcówki)
* robot.rviz
* robotZablokowane.urdf.xacro.xml (zawiera opis modelu manipulatora z wyłączonymi stawami- połączenia "fixed")
* robotRuch.urdf.xacro.xml (opis modelu z ruchomymi połączeniami- "revolute") 

Oba pliki xacro wczytują parametry z plików yaml.

# Uruchomienie

***
W celu uruchomienia programu nalezy najpierw pobrać paczkę z repozytorium i zbudować ją poleceniem 

`colcon build`

Następnie nalezy dodać środowisko do źródeł. Wtedy żeby uruchomić program wystarczy użyć polecenia:

`ros2 launch lab2 zablokowane.launch.py` dla wariantu ze stacjonarnym robotem.

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab2/dokumentacja/zablokowane.png)

`ros2 launch lab2 move.launch.py` dla wariantu z ruchomym robotem.

W obu przypadkach pojawi się okno aplikacji rViz z widocznym robotem.
W przypadku ruchomego robota, należy również w drugim oknie wykonać polecenie:

`ros2 launch lab2 joint.launch.py` 

Wtedy węzeł _joint_state_publisher_ zada robotowi prostą zapętloną sekwencje ruchów.

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab2/dokumentacja/ruchome.png)

# Wygląd 
1. manipulator w wersji z zablokowanymi stawami (`robotZablokowane.urdf.xacro.xml`):

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab2/dokumentacja/manipulator.png)

1. manipulator w ruchu (`robotRuch.urdf.xacro.xml`):

![](https://github.com/pw-eiti-anro-21l/bednarz_markowski/blob/main/lab2/dokumentacja/wruchu.png)

