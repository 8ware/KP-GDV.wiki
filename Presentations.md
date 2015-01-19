Zwischenpräsentation
====================

Struktur
--------

### Motivation

* Arm und Kinect sollen in gemeinemen Koordinatensystem arbeiten

### Probleme

* Arm zum laufen bringen (Plattformunabhängig)
* Kinect zum laufen bringen (Plattformunabhängig)
* Starrkörpertransformation der Koordinatenursprünge
* Kalibrierung
* Abweichung des Arms finden
* Verhindern, dass der Arm sich aufhängt (Deadzones)

### UML

* Architektur
* für uns Klassendiagramm
* Zustandsdiagramm

### Mock Implementationen

* Ziel: Umgebung schaffen, in der die Kalibrierung entwickelt und getestet werden kann, ohne, dass man den Arm und Kamera braucht.
* grundlegende Funktionalität muss vorhanden sein und richtig funktionieren, damit Vertrauen in die mathematischen Teile des Algorithmus gegeben ist.

#### Mock Arm

* Simuliert alle Funktionen des Arms mit oder ohne Ungenauigkeiten(Die beim echten Arm nicht abzuschalten gehen)

#### Mock Vision

* TODO:  BITTE ERGÄNZEN
* was soll das sein, wozu ist das gut, wie funktioniert das?

### Arm

* Koordinatensystem
  * in Metern (Float)
  * Koordinatenursprung liegt etwa auf Position des ersten Aktuators
  * angegebene Position ist zwischen den Fingern
  * positive X Richtung zeigt nach links
  * negative Y Richtung zeigt zum Tisch
  * positive Z Richtung zeigt nach oben
* Steuerungsmöglichkeiten via Programm
  * virtueller Joystick (push Button Rotate; wait; release Button Rotate;)
  * Position im Koordinatensystem setzen (set_targetcart)
  * Position aller Motoren setzen (set_targetang)
* Probleme beim Arm
  * beim Versuch via set_tagetcart an unmögliche Position zu fahren versucht es der Arm trotzdem
  * Versucht der Arm durch seinen Ursprung durchzufahren schrammt der sehr unschön an sich vorbei (Fehlerquelle)
  * 'extrem' ungenau, etwa 8 cm (Wir untersuchen das noch)
  * nach jedem set_targetcart entfernt sich die Rotation vom gesetzen Wert
  * auf der Stelle rotieren führt dazu, dass der Arm etwa 5 cm nach nnten ruckelt
* Lösung der Probleme
  * Definition von Zonen, in die der Arm nicht fahren soll (nicht zu nah an sich ran, nicht zu weit weg)
  * Genauen offset/Grund für die Fehler finden um Gegenmaßnahmen zu finden
  * Rotation nach einigen moveto befehlen wieder herstellen
  * set_targetcart nicht zum Rotieren der Hand verwenden (Ruckelt nicht nach unten bei virtuellem Joystick) 


### Vision / Recognition

### Ausblick

### Demo

Demo
----

1. Kalibrierung
2. Greifen

