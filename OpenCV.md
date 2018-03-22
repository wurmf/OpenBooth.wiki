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
**System.load([LibraryPfad])** zu laden. Dazu wird das Betriebssystem des Hostsystems erkannt und die entsprechende Library von den Ressources ins Home Verzeichnis in den Ordner **.fotostudio** kopiert und von dort geladen.

## Verwendung der OpenCV Library

Nachdem die Library einmal über den OpenCVLoader geladen wurde, ist sie eigentlich recht einfach zu bedienen.

Der Datentyp in dem Bilder in der OpenCV Library gespeichert werden ist **Mat** (wie Matrix), ähnlich wie z.B. in Matlab.

Es gibt einerseits die Möglichkeit gespeicherte Bilder direkt über OpenCV Library mit **Imgcodecs.imread()** als Mat zu laden und über **Imgcodecs.imwrite()** zu speichern,andererseits werden innerhalb des Programms Bilder als BufferedImages weitergegeben, das dies das bevorzugte Java eigene Bildformat zur Bildbearbeitung ist.

Zum Glück ist es leicht möglich BufferedImages in Mat zu konvertieren als auch umgekehrt, auch wenn dafür der Code selbst geschrieben werden musste.
Zur Kapselung dieser Funktionalität steht die Klasse **ImageHandler** zur Verfügung.

Die **Imgproc** Klasse von OpenCV stellt fertige Methoden zur Bildverarbeitung zur Verfügung, so z.B. die Methoden **Imgproc.cvtColor()** und **Imgproc.resize()**.

Um Arbeitsspeicher zu sparen ist es auf sinnvoll die Methode mat.release() aufzurufen, sobald ein Mat Objekt nicht mehr benötigt wird, es ist aber nicht unbedingt nötig, weil dieser Aufruf sonst von GarbageCollector der JVM erfolgt.