# **Opis plików źródłowych:**
### 1. turtle.launch
   Plik przechowujący dane uruchamiania środowiska.
### 2. package.xml
Plik .xml przechowujący informacje o dopietych bibliotekach i metodach, wraz z informacjami dotyczącymi licencji i danych programu (np. wersja, twórcy).
### 3. talker.cpp
Plik źródłowy programu sterującego zawierający instrukcje przetwarzające wejścia z klawiatury na dane wyjściowe do środowiska z żółwiem.

# **Instrukcja**
Na początku należy wykonać `source /opt/ros/kinetic/setup.bash`.
Aby uruchomić środowisko należy przejśc od katalogu głównego ~/anro i uruchomic plik turtle.launch z pakietu lab1 za pomocą komendy `roslaunch lab1 turtle.launch`.
Sterowanie przy pomocy klawiatury:
* j- skręcenie w lewo
* k- cofnięcie
* l- skręcienie w prawo
* i- do przodu
* q- zakończenie działania środowiska (po zakończeniu należy zamknąć wszystko przy pomocy CTRL+C)


# **Struktura dzialania**
Uruchamiany jest napisany w trakcie laboratorium program pakietu `lab1` (nazwa talker), ktory publikuje na temat `chatter`  wiadomosci typu `geometry_msgs/Twist`. Temat jest przekierowywany do tematu `turtle1/cmd_vel`. Wiadomosci odberane sa przez program pakietu `turtlesim` (nazwa sim).

***
![Struktura](https://github.com/postep/anro/blob/master/src/lab1/rosgraph.png)
