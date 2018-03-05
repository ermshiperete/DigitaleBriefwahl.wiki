Der Stimmberechtigte erhält eine Datei mit der Endung `.wahl`, z.B. `Vereinswahlen_2018.wahl`.
Sofern der [[ Launcher | Installation ]] installiert ist, kann die Datei einfach durch Doppelklick
geöffnet werden. Das Programmfenster zeigt die aktuellen Wahlen als Tabs an.

Jeder Tab enthält die für diese Wahl möglichen Kandidaten. Mittels des Weiter- bzw. Zurück-Buttons
kann zwischen den Tabs gewechselt werden. Auf der letzten Tab-Seite kann mit Hilfe des Abschicken-Buttons
die Wahl abgeschlossen werden. Dabei wird geprüft, dass die Anzahl der abgegebenen Stimmen korrekt ist.
Anschliessend wird der Stimmzettel mit dem öffentlichen Schlüssel des Wahlausschusses verschlüsselt
und eine Email vorbereitet, die den verschlüsselten Stimmzettel als Anhang enthält. Der Dateiname des
verschlüsselten Stimmzettels ist zufällig um eine Zuordnung zu einer Person zu erschweren.

Über das Menü ist es möglich, einen unverschlüsselten ausgefüllten Stimmzettel abzuspeichern. Dabei wird der Stimmzettel im temporären Verzeichnis abgespeichert. Der Dateiname wird in einer Meldung angezeigt.

Ebenfalls ist es möglich, den öffentlichen Schlüssel des Wahlausschusses abzuspeichern. Der Dateiname wird ebenfalls in einer Meldung angezeigt.

## Linux

Um die Anwendung unter Linux aufzurufen, muss [Mono](http://www.mono-project.com/download/) auf dem Rechner installiert sein. Die Datei `Wahl.exe` abspeichern (z.B. in `/tmp`) und anschliessend in einem Terminalfenster folgendes Kommando eingeben:

    mono --debug /tmp/Wahl.exe

## Mac OSX

Theoretisch ist die Anwendung auch unter OSX lauffähig, sofern [Mono](http://www.mono-project.com/download/) installiert ist. Allerdings konnte das mangels zur Verfügung stehender Hardware nicht getestet werden. Die notwendigen Schritte dürften denen von Linux entsprechen.