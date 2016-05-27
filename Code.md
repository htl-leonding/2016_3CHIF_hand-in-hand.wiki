#Kurzbeschreibung
Unser ganzes Projekt wird in Java Entwickelt, dabei handelt es sich um ein Maven-Projekt.

#Struktur
<p allign="center">
    <img src="http://i.imgur.com/TW2wX0S.png">
</p>

#Klassen
##PortListener
Diese Klasse stellt die Verbindung zwischen dem Arduino und dem PC auf. Ist auch dafür da um die Eingabe der Benutzer, mit dem Buttons, zu bearbeiten und an die Controller Klasse weiter zu geben.

Verbindungsaufbau:
<p allign="center">
    <img src="http://i.imgur.com/jSB278J.png">
</p>

Vom Port lesen:
<p allign="center">
    <img src="http://i.imgur.com/iJcw0QZ.png">
</p>

##Controller
Der Controller bearbeitet die Informationen die er von PortListener entgegennimmt. Nicht zugewiesene Buttons werden vom Controller einer Funktion zugewiesen und in einer Liste gespeichert. Falls ein Button gedrückt wird der schon in der Liste gespeichert ist wird die jeweilige Funktion ausgeführt.

Tasteneingabe verarbeiten:
<p allign="center">
    <img src="http://i.imgur.com/TrKQRvk.png">
</p>

Neue Tasten eintragen
<p allign="center">
    <img src="http://i.imgur.com/m02sirj.png">
</p>

##Key
In der Klasse Key wird ein Button mit der jeweiligen Funktion gespeichert und im Controller in einer Liste geführt.

#Programmablauf
<p allign="center">
    <img src="http://i.imgur.com/FPD4HOS.png">
</p>

#Bibliotheken
##RXTX
Ermöglicht die serielle und parallele Kommunikation mit der JDK. RXTX wurde Anfang 1997 Entwickelt und wurde seitdem immer weiter bearbeitet. Die neuste Verion ist rxtx-2.1-7, die Anfang 2006 veröffentlicht wurde. Mehr Informationen über diese Bibliothek finden man [hier](http://users.frii.com/jarvi/rxtx/index.html).

***
* [Home](https://github.com/htl-leonding/2016_3CHIF_hand-in-hand/wiki/Home)
* [Über das Projekt](https://github.com/htl-leonding/2016_3CHIF_hand-in-hand/wiki/%C3%9Cber-das-Projekt)
* [Versionen](https://github.com/htl-leonding/2016_3CHIF_hand-in-hand/wiki/Versionen)
* [Feautures](https://github.com/htl-leonding/2016_3CHIF_hand-in-hand/wiki/Feautures)