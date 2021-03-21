# Wprowadzenie
Naszym zadaniem było napisanie prostego węzła ros do sterowania żółwiem z symulatora turtlesim za pomocą przycisków z klawiatury (wczytanych jako parametry).

Zadanie zostało wykonane w taki sposób, że żółw może poruszać się tylko wzdłuż osi x (do przodu i do tyłu) oraz obracać się w miejscu (w lewo i w prawo).
# Pliki źródłowe
Paczka zawierająca węzeł sterowania nazywa się lab1.
Plik zawierający kod programu do sterowania żółwiem nazywa się my_teleop.py.
# Uruchomienie
Po pobraniu paczki z repozytorium, do uruchomienia wystarczy, po uprzednim zbudowaniu paczki i dodaniu jej do źródeł, uruchomić plik launch komendą:

 `ros2 launch lab1 zad1.launch.py`

Na ekranie pojawią się wtedy 2 nowe okna - symulator turtlesim i okno konsolowe z programem do sterowania (na którym wyświetlą się wstępnie ustawione klawisze, którymi się steruje).
# Zmiana parametrów
Klawisze używane do sterowania żółwiem są przechowywane jako parametry. Domyślnie po uruchomieniu programu są to klawisze w, s, a, d.
Odpowiadają im odpowiednio nazwy parametrów: up, down, left, right.
W dowolnym momencie po uruchomieniu węzła możliwa jest zmiana klawiszy sterujących poprzez komendę:

 `ros2 param set /program <parametr> <nowy klawisz>`

Zmiany można również dokonać w pliku zad1.launch.py.
# Mechanizm komunikacji
Komunikacja między węzłami działa w następujący sposób: stworzony przez nas węzeł sterowania o nazwie "program" (jako publisher) wysyła nowe prędkości (przez zmienną Twist) do żółwia, zaś symulator turtlesim (/sim) nasłuchuje tych danych.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/RN2tJQC/163970215-261904632086317-1645089458186026170-n.png" alt="163970215-261904632086317-1645089458186026170-n" border="0"></a>