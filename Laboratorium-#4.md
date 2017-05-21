# **Opis plików źródłowych:**

### **1.  rviz.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska z robotem o ruchomych stawach prowadzonym dzięki robot_state_publisher oraz programu obsługującego serwer i klienta interpolacji jint.

### **2.  rviz2.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska z elementem Pose w formie Axis oraz odpowiednim programem oint przygotowanym do obsługi strony serwera i klienta do interpolacji ruchu tego elementu.

### **3.  package.xml**
Plik .xml przechowujący informacje o dopietych bibliotekach i metodach, wraz z informacjami dotyczącymi licencji i danych programu (np. wersja, twórcy).

### **4.  dynamic.urdf**
Plik przechowujący dane na temat modelu robota o ruchomych stawach.

### **5.  urdf.rviz, urdf2.rviz oraz urdf.vcg**
Plik przechowujący konfigurację rviz dla jint oraz oint.

# **Instrukcja**
Na początku należy wykonać source `opt/ros/kinetic/setup.bash`. Aby uruchomić środowisko należy przejść od katalogu głównego `~/anro`, wykonać komendę `catkin_make` w celu skompilowania kodu c++ i uruchomić model komendą:

* **`roslaunch lab4 rviz.launch`** - model robota z interpolacją stawów (liniową i trapezową).

* **`roslaunch lab4 rviz2.launch`** - model Pose wraz z Path, który wskazuje ruch jaki nastąpił w ciągu ostatniej interpolacji.

## Graf pokazujący współpracę `jint` z `robot_state_publisher` ##
![](https://github.com/postep/anro/blob/master/src/lab4/graph/rosgraph1.png)


## Graf pokazujący współpracę `oint` z `interfejsem RVIZ` ##
![](https://github.com/postep/anro/blob/master/src/lab4/graph/rosgraph2.png)