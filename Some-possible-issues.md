# Some possible issues… when using this UbikSimClass Project
* JDK 6 (or superior) and Java 3D is necessary. 
      * We know that installing Java 3D is tough. But don’t use UbikSim without making sure that Java 3D works. 
      * Some simple classes using Java3D are available online.
      * In general, you have to put the Java 3D files in your JDK folder. Assuming JDK in path X= “C:\Program Files\Java\jdk1.6.0_41”
             * X\jre\bin\j3dcore-ogl.dll
             * X \jre\lib\ext\ j3dcore.jar
             * X \jre\lib\ext\ j3dutils.jar
             * X \jre\lib\ext\ vecmath.jar
             * And make sure that your IDE is using the JDK where you have put the Java3D classes.

* NetBeans is only a suggestion! 
    * Eclipse is a great IDE too, the project is also given as an Eclipse project if you wish. 
    * You can also use apache ant directly to compile and run the project (“ant run”)
    * Other option is using Java directly to run the main classes which are in the dist package. 

* When opening the NetBeans project (or Eclipse)
    * It can give errors about the JDK used. Change it in the libraries menu.
    * It also can give errors about references, more specifically, about JUnit. Just ignore it, it will work.
    * "Could not reserve enough space for object heap", change   -Xms512m  -Xmx2048m in VM options (Project properties, run)
    * Sometimes, the project cannot find the main class (EscapeSimWithGUI); in this case, you could try to import the project in Eclipse and use it instead.

* A reasonable amount of space in hard disk is required (about 500 MB), otherwise it will give some exception about the .ubiksim file (hotel.ubiksim can’t be read). 3D models are very space consuming.