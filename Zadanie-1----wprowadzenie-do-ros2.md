# Wprowadzenie
Naszym zadaniem było napisanie prostego węzła ros do sterowania żółwiem z symulatora turtlesim za pomocą przycisków z klawiatury (wczytanych do węzła jako parametry).
# Pliki źródłowe
Paczka zawierająca węzeł sterowania nazywa się lab1.
Plik zawierający program sterujący żółwiem nazywa się my_teleop.py.
# Uruchomienie
Po pobraniu paczki z repozytorium, do uruchomienia wystarczy, po uprzednim zbudowaniu paczki i dodaniu jej do źródeł, uruchomić plik launch komendą:

 `ros2 launch lab1 zad1_launch.py`

Na ekranie pojawią się wtedy 2 nowe okna - symulator turtlesim i okno konsolowe z programem do sterowania.
# Zmiana parametrów
Klawisze używane do sterowania żółwiem są przechowywane jako parametry. Domyślnie po uruchomieniu programu są to klawisze w,s,a,d.
Odpowiadające im parametry nazywają się up,down,left,right.
W dowolnym momencie po uruchomieniu węzła możliwa jest zmiana klawiszy sterujących poprzez komende:

 `ros2 param set /program <parametr> <nowy klawisz>`

# Mechanizm komunikacji
Komunikacja między węzłami działa w następujący sposób. Stworzony przez nas węzeł sterowania wysyła nowe prędkości dla żółwia na temat, którego słuchaczem jest symulator turtlesim.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/RN2tJQC/163970215-261904632086317-1645089458186026170-n.png" alt="163970215-261904632086317-1645089458186026170-n" border="0"></a>