# OPENCV NO LONGER NECESSARY
**OpenCV-binaries are now included via maven-dependencies and packaged in the jar-file at build time. This means that the library no longer has to be installed manually for the software to be executable.**

# OpenCV

## Library laden
Die OpenCV Library ist eine Library, die eigentlich in C/C++ geschrieben ist.
Allerdings existieren von den OpenCV Machern herausgegebene gut getestete java Bindings dafür,
die man über ein Maven Repository leicht beziehen kann.

Die Java Bindings machen allerdings nichts anderes als die Java - Aufrufe auf die Aufrufe der nativen Library zu mappen.
Deshalb ist es notwendig, dass die "eigentliche" OpenCV Library zur Laufzeit geladen wird.
Die wird in unserem Projekt über die OpenCVLoader Klasse erledigt.
Ist die OpenCV Library bereits auf dem System installiert, bzw. findet Java die Library im Verzeichnis, in dem normalerweise Librarys abgespeichert werden,
so wird sie mit dem Aufruf **System.loadLibrary(Core.NATIVE_LIBRARY_NAME)** geladen.
Um unsere Anwendung unabhängiger von Dependencies zu machen, gibt es als Fallback aber auch die Möglichkeit explizit den Pfad zur Library anzugeben und mit
**System.load([LibraryPfad])** zu laden. 

~~Dazu wird das Betriebssystem des Hostsystems erkannt und die entsprechende Library von den Ressources ins Home Verzeichnis in den Ordner **.fotostudio** kopiert und von dort geladen.~~

It is possilble, that the OpenCV library must be compiled for every different hardware architecture. It is now loaded from the directory **opencv-3.2.0** in the home directory and must be compiled using the instructions below:

## Compilation Instructions for OpenCV Library
Prerequisite: 
Cmake, ant, gcc, ffmpeg, gphoto2 installed
JAVA_HOME variable set

1. Download OpenCV Version 3.2.0 Zip File
2. Unzip in Home Directory
3. In terminal go to opencv 3.2.0 directory
4. mkdir build
5. cd build
6. cmake -DBUILD_SHARED_LIBS=OFF ..
7. make -j4
8. sudo make install


https://docs.opencv.org/trunk/d7/d9f/tutorial_linux_install.html
https://thelazydev.net/blog/post/opencv-with-java-1-installation-on-linux


## Verwendung der OpenCV Library

Nachdem die Library einmal über den OpenCVLoader geladen wurde, ist sie eigentlich recht einfach zu bedienen.

Der Datentyp in dem Bilder in der OpenCV Library gespeichert werden ist **Mat** (wie Matrix), ähnlich wie z.B. in Matlab.

Es gibt einerseits die Möglichkeit gespeicherte Bilder direkt über OpenCV Library mit **Imgcodecs.imread()** als Mat zu laden und über **Imgcodecs.imwrite()** zu speichern,andererseits werden innerhalb des Programms Bilder als BufferedImages weitergegeben, das dies das bevorzugte Java eigene Bildformat zur Bildbearbeitung ist.

Zum Glück ist es leicht möglich BufferedImages in Mat zu konvertieren als auch umgekehrt, auch wenn dafür der Code selbst geschrieben werden musste.
Zur Kapselung dieser Funktionalität steht die Klasse **ImageHandler** zur Verfügung.

Die **Imgproc** Klasse von OpenCV stellt fertige Methoden zur Bildverarbeitung zur Verfügung, so z.B. die Methoden **Imgproc.cvtColor()** und **Imgproc.resize()**.

Um Arbeitsspeicher zu sparen ist es auf sinnvoll die Methode mat.release() aufzurufen, sobald ein Mat Objekt nicht mehr benötigt wird, es ist aber nicht unbedingt nötig, weil dieser Aufruf sonst von GarbageCollector der JVM erfolgt.
