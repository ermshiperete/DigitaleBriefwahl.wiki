Nachdem die Schlüssel erzeugt sowie die `wahl.ini` erstellt wurde, kann die DigitaleBriefwahl-Anwendung
gepackt und an die Wahlberechtigten verschickt werden.

Dazu muss die Datei mit dem öffentlichen Schlüssel (`<Schlüssel-ID>.asc`) sowie die `wahl.ini` in das Verzeichnis mit den Binärdateien
kopiert werden. Anschliessend die Datei `Packer.exe` aufrufen. Diese Anwendung erstellt eine .wahl-Datei, die
alles enthält, was zum Ausführen der Digitalen Briefwahl notwendig ist. Der dabei erzeugte Dateinamen richtet
sich nach dem Titel der Wahlen, also z.B. `Vereinswahlen_2018.wahl`. Anschließend wird die .wahl-Datei in ein
GitHub Gist hochgeladen. Dafür ist ein GitHub Token notwendig.

### Alternatives Vorgehen

Alternativ kann der Parameter `--no-gist` and `Packer.exe` übergeben werden und die .wahl-Datei manuell auf
einen öffentlich zugänglichen Server hochgeladen werden, z.B. Google Drive oder Microsoft OneDrive. Der Link, unter dem die Datei heruntergeladen werden kann, muss anschliessend im
Packer-Programm eingegeben werden. Daraufhin wird eine .wahlurl-Datei erzeugt (z.B.
`Vereinswahlen_2018.wahlurl`).

**Achtung!** Bitte sicherstellen, dass die Datei für jedermann ohne Anmeldung herunterladbar ist.

**Hinweis:** Falls die Datei auf Microsofts OneDrive hochgeladen wird, bitte "Embed"-Code erzeugen
[[1]](https://bydik.com/onedrive-direct-link/) und den gesamten Code auf der Kommandozeile eingeben.

**Hinweis:** Falls die Datei auf Google Drive hochgeladen wird, kann die "Get Link"-Funktion verwendet werden.
Das Packer-Programm wandelt diesen Link um in einen Link, der ein direktes Download erlaubt.

Die .wahlurl-Datei kann nun an die Wahlberechtigten verschickt werden. Die `Packer.exe` versucht, die notwendigen
Dateien als Anhang an eine Email anzuhängen. Falls das scheitert werden zusätzlich die Dateinamen der .wahl-Datei
sowie des leeren Stimmzettels und öffentlichen Schlüssels (beides für die manuelle Verschlüsselung) angezeigt,
die an eine Email angehängt werden sollten.

  **Hinweis:** Bitte in der Email einen Link auf das [Wiki](https://github.com/ermshiperete/DigitaleBriefwahl/wiki/Installation)
  einfügen, damit die Wähler bei Problemen erst einmal dort nach Hilfe suchen können.

Es empfiehlt sich, die Wahl durch Ausführen der .wahlurl-Datei zu testen.

[1] https://bydik.com/onedrive-direct-link/

[[ Weiter mit: Durchführung der Wahl | Durchführung der Wahl ]]