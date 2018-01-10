Nachdem die Schlüssel erzeugt sowie die `wahl.ini` erstellt wurde, kann die DigitaleBriefwahl-Anwendung gepackt und an die Wahlberechtigten verschickt werden.

Dazu muss die Datei mit dem öffentlichen Schlüssel sowie die `wahl.ini` in das Verzeichnis mit den Binärdateien kopiert werden. Anschliessend die Datei `Packer.exe` aufrufen. Diese Anwendung erstellt eine ausführbare Datei `Wahl.exe`, die alles enthält, was zum Ausführen der Digitalen Briefwahl notwendig ist.

Die Datei `Wahl.exe` kann nun an die Wahlberechtigten verschickt werden.

Es empfiehlt sich, die `Wahl.exe` zu testen, indem sie in ein temporäres Verzeichnis kopiert und dann ausgeführt wird. Außerdem sollte aus der `Wahl.exe` heraus ein leerer Stimmzettel sowie der öffentliche Schlüssel geschrieben werden. Diese beiden Dateien sollten zusammen mit der `Wahl.exe` an die Wahlberechtigten verschickt werden, um eine Beteiligung an der Wahl auch ohne den Aufruf von `Wahl.exe` zu ermöglichen.