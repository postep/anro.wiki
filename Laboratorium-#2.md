# **Opis plików źródłowych:**

### **1.  rviz.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska z robotem o sztywnych stawach.

### **2.  rviz2.launch**
Plik przechowujący istotne dane służące do poprawnego uruchomienia środowiska z robotem o ruchomych stawach.

### **3.  package.xml**
Plik .xml przechowujący informacje o dopietych bibliotekach i metodach, wraz z informacjami dotyczącymi licencji i danych programu (np. wersja, twórcy).

### **4.  first.urdf**
Plik przechowujący dane na temat modelu robota o sztywnych stawach.

### **5.  dynamic.urdf**
Plik przechowujący dane na temat modelu robota o ruchomych stawach.

### **6.  urdf.rviz oraz urdf.vcg**
Plik przechowujący konfigurację rviz.

# **Instrukcja**
Na początku należy wykonać source /opt/ros/kinetic/setup.bash. Aby uruchomić środowisko należy przejśc od katalogu głównego ~/anro i uruchomić wybrany z modeli statyczny bądź dynamiczny jedną z poniższych komend:

* **`roslaunch lab2 rviz.launch`** - model statyczny

* **`roslaunch lab2 rviz2.launch`** - model dynamiczny

## Graf pokazujący współpracę joint_state_publisher ##
![](https://github.com/postep/anro/blob/master/src/lab2/graphs/rviz2.png)