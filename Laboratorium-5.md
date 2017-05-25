# **Opis plików źródłowych:**

### **1.  rviz1.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska wraz z rviz, ikin, oint i ocmd.

### **3.  dynamic.urdf**
Plik przechowujący dane na temat modelu robota o ruchomych stawach.

### **4.  ikin.cpp**
Plik przechowujacy program obliczajacy kinematyke odwrotna na podstawie wiadomosci PoseStamped.

### **5.  oint.cpp**
Plik przechowujacy program wyliczajacy pozycje koncowki robota i publikujacy wiadomosci PoseStamped.

### **4.  ocmd.cpp**
Plik przechowujacy program wywołujący serwis programu oint.

# **Instrukcja**
Na początku należy wykonać source `opt/ros/kinetic/setup.bash`. Aby uruchomić środowisko należy przejść od katalogu głównego `~/anro`, wykonać komendę `catkin_make` w celu skompilowania kodu c++ i uruchomić model komendą:

* **`roslaunch lab4 rviz.launch`**

w celu zadawania pozycji koncówki nalezy wpisywac polecenia do programu ocmd w formacie:
[x] [y] [z] [czas] [typ interpolacji]

## Graf pokazujący współpracę programow ##
![](https://github.com/postep/anro/blob/master/src/lab4/graph/rosgraph_lab5.png)