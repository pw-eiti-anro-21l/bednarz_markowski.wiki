# Wprowadzenie

***
Naszym zadaniem było wymodelowanie prostego manipulatora opisanego macierzą D-H z wejściówki zajęć laboratoryjnych.
Następnie dany manipulator mieliśmy wprawić w ruch prostym programem, a efekty zaobserwować w programie rViz.

# Pliki źródłowe

***
Paczka zawierająca rozwiązanie zadania nazywa się lab2. Znajdują się w niej 2 pliki launch odpowiadające za uruchomienie programu rViz w 2 konfiguracjach - z robotem ruszającym się i z robotem z zablokowanymi stawami. Program sterujący ruchami robota nazywa się _joint_state_publisher.py_.

# Działanie

***
Wpierw należy przeliczyć parametry z macierzy D-H  
(napisz tu cos o tym jak to przelicza do tego yamla i potem do urdf bo ja nie wiem xd)



# Uruchomienie

***
W celu uruchomienia programu nalezy najpierw pobrać paczkę z repozytorium i zbudować ją poleceniem 

`colcon build`

Następnie nalezy dodać środowisko do źródeł. Wtedy żeby uruchomić program wystarczy użyć polecenia:

`ros2 launch lab2 zablokowane.launch.py` dla wariantu ze stacjonarnym robotem.

`ros2 launch lab2 move.launch.py` dla wariantu z ruchomym robotem.

W obu przypadkach pojawi się okno aplikacji rViz z widocznym robotem.
W przypadku ruchomego robota, program _joint_state_publisher.py_ zada robotowi prostą zapętloną sekwencje ruchów.
