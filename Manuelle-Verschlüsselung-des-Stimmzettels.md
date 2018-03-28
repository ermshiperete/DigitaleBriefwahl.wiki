## Voraussetzungen

Bevor der Stimmzettel manuell verschlüsselt werden kann, muss GPG installiert werden. Unter Windows
empfiehlt sich z.B. die Installation von [Gpg4win](https://www.gpg4win.org).

## Manuelle Verschlüsselung

Der Stimmzettel kann entweder in der Digitalen Briefwahl-Anwendung (die durch Öffnen der `.wahlurl`-Datei
gestartet werden kann) ausgefüllt und dann abgespeichert werden, oder direkt der Stimmzettel aus der
Email ausgefüllt werden. Dabei bitte die Reihenfolge der Kandidaten nicht ändern, sondern einfach die
der Reihenfolge entsprechende Nummer vor den Kandidaten schreiben. Z.B.

	Vereinswahlen 2018
	==================

	Geschäftsführer
	---------------
	(J=Ja, E=Enthaltung, N=Nein)
	1. [N] Christopher Robin

	Vorstand
	--------
	(1 Stimme; Wahl mit 1. kennzeichnen)
	   Donald Duck
	1. Fred Flintstone
	   Peter Pan

	Feldbeirat
	----------
	(6 Stimmen; Wahl der Reihenfolge nach mit 1.-6. kennzeichnen)
	2. Beast
	4. Bambi Deer
	   Daffy Duck
	6. Dumbo Flying-Elephant
	   Clark Kent
	3. Simba Lion
	   Mickey Mouse
	   Nemo
	1. Winnie the Pooh
	5. Roger Rabbit

	27b4799f-60dc-45e7-9acb-85df437e2386

**Hinweis:** Damit aus dem (verschlüsselten) Stimmzettel nicht auf den Wähler geschlossen werden kann,
sollten keine sonstigen Änderungen an der Stimmzetteldatei vorgenommen werden, d.h. es sollte darauf
geachtet werden, dass keine zusätzlichen (Leer-)Zeichen eingefügt oder gelöscht werden. Allerdings
sollte die sich am Ende des Stimmzettels befindliche Zufallszahl unter Beibehaltung der Länge
abgeändert werden.

Mittels der unverschlüsselten Stimmzetteldatei sowie der Datei mit dem öffentlichen Schlüssel des Wahlausschusses
ist es möglich, die Verschlüsselung des Stimmzettels selbst vorzunehmen. Dafür muss erst der öffentliche Schlüssel
des Wahlausschusses in GPG importiert werden. Die folgenden Befehle bitte im Terminal-Fenster
(Eingabeaufforderung) ausführen:

     gpg --import Vereinswahlen_2018_13D30BFB8207E55E.asc

Die daraufhin erfolgende Ausgabe sieht ungefähr so aus:

     gpg: key 13D30BFB8207E55E: "Briefwahltest <election@example.com>" not changed
     gpg: Total number processed: 1
     gpg:              unchanged: 1

Die ausgegebene Schlüssel-ID `13D30BFB8207E55E` (der nicht mit dem Dateinamen identisch sein muss!) wird benötigt, um
den Stimmzettel zu verschlüsseln:

    gpg --out Vereinswahlen_2018_d82dbdda091a4906a1ae681fecb75dca.gpg --encrypt
       --recipient 13D30BFB8207E55E Vereinswahlen_2018_d82dbdda091a4906a1ae681fecb75dca.txt

Die damit erzeugte Datei `*.gpg` sollte nun als Anhang einer Email verschickt werden.

Die unverschlüsselte Stimmzetteldatei (im Beispiel oben `Vereinswahlen_2018_d82dbdda091a4906a1ae681fecb75dca.txt`) kann
entweder in der Digitalen Briefwahl-Anwendung ausgefüllt und dann abgespeichert werden, oder ein leerer Stimmzettel
erzeugt werden. Ebenso wird in den meisten Fällen ein leerer Stimmzettel zusammen mit der .wahl-Datei verschickt werden,
der in einem Texteditor bearbeitet und abgespeichert werden kann. Dabei sollte die Zufallszahl im Dateinamen
(`d82dbdda091a4906a1ae681fecb75dca` im Beispiel) auf einen beliebigen zufälligen Wert geändert werden, um die Zuordnung
zwischen Stimmzettel und Wähler zu erschweren. Wenn die (ausgefüllte oder leere) Stimmzetteldatei aus der Digitalen
Briefwahl-Anwendung heraus abgespeichert wurde, erhält sie automatisch einen zufälligen Namen.

**Achtung:** Die Stimmzetteldatei nur mit dem öffentlichen Schlüssel des Wahlausschusses verschlüsseln. Keinesfalls
mit dem eigenen Schlüssel unterschreiben/signieren, da die Wahl sonst nicht mehr geheim ist!