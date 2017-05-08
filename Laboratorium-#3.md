# **Opis plików źródłowych:**

### **1.  rviz2.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska z robotem o ruchomych stawach prowadzonym dzięki robot_state_publisher oraz dwóch strzałek, jednej sterowanej dzięki algorytmowi NONKDL oraz drugiej sterowanej przy pomocy KDL.

### **2.  package.xml**
Plik .xml przechowujący informacje o dopietych bibliotekach i metodach, wraz z informacjami dotyczącymi licencji i danych programu (np. wersja, twórcy).

### **3.  dynamic.urdf**
Plik przechowujący dane na temat modelu robota o ruchomych stawach.

### **4.  urdf.rviz oraz urdf.vcg**
Plik przechowujący konfigurację rviz z dodanymi 2 strzałkami (Pose).

# **Instrukcja**
Na początku należy wykonać source `opt/ros/kinetic/setup.bash`. Aby uruchomić środowisko należy przejść od katalogu głównego `~/anro`, wykonać komendę `catkin_make` w celu skompilowania kodu c++ i uruchomić model komendą:

* **`roslaunch lab3 rviz2.launch`** - model podstawowy, wraz z pozycjami NONKDL i KDL

## Graf pokazujący współpracę `joint_state_publisher` z `robot_state_publisher`, `NONKDL_DKIN` oraz `KDL_DKIN` ##
![](https://github.com/postep/anro/blob/master/src/lab3/graphs/rviz3.png)