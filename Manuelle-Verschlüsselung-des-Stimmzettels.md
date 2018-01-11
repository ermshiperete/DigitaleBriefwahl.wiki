Der Stimmzettel kann entweder in der `Wahl.exe` ausgefüllt und dann abgespeichert werden, oder direkt der Stimmzettel aus der Email ausgefüllt werden. Dabei bitte die Reihenfolge der Kandidaten nicht ändern, sondern einfach die der Reihenfolge entsprechende Nummer vor den Kandidaten schreiben. Z.B.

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

**Hinweis:** Damit aus dem (verschlüsselten) Stimmzettel nicht auf den Wähler geschlossen werden kann, sollten keine sonstigen Änderungen an der Stimmzetteldatei vorgenommen werden, d.h. es sollte darauf geachtet werden, dass keine zusätzlichen (Leer-)Zeichen eingefügt oder gelöscht werden. 

Mittels der unverschlüsselten Stimmzetteldatei sowie der Datei mit dem öffentlichen Schlüssel des Wahlausschusses ist es möglich, die Verschlüsselung des Stimmzettels selbst vorzunehmen. Dafür muss erst der öffentliche Schlüssel des Wahlausschusses in GPG importiert werden:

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

Die unverschlüsselte Stimmzetteldatei (im Beispiel oben `Vereinswahlen_2018_d82dbdda091a4906a1ae681fecb75dca.txt`) kann entweder in der `Wahl.exe` ausgefüllt und dann abgespeichert werden, oder ein leerer Stimmzettel in einem Texteditor abgespeichert werden. In letzterem Fall sollte die Zufallszahl im Dateinamen (`4f05348dfc3c4c0eabf18ee4c4637ba3` im Beispiel) auf einen beliebigen zufälligen Wert geändert werden, um die Zuordnung zwischen Stimmzettel und Wähler zu erschweren. Wenn die Stimmzetteldatei aus der `Wahl.exe` heraus abgespeichert wurde, erhält sie automatisch einen zufälligen Namen.

**Achtung:** Die Stimmzetteldatei nur mit dem öffentlichen Schlüssel des Wahlausschusses verschlüsseln. Keinesfalls mit dem eigenen Schlüssel unterschreiben/signieren, da die Wahl sonst nicht mehr geheim ist!