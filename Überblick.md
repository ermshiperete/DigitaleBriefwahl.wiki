Diese Seite gibt einen Überblick über den Ablauf einer Wahl und die dabei beteiligten Personen.

## Beteiligte Personen

* **Wahlausschuss**: zuständig für die Durchführung der Wahl sowie die Auszählung der Stimmzettel
* **Verwaltung**: verschickt Stimmzettel an die Wahlberechtigten; nimmt die ausgefüllten, verschlüsselten Stimmzettel
  entgegen und speichert sie in einem Verzeichnis ab, auf das der Wahlausschuss zum Wahltag Zugriff hat. Die
  Verwaltung hat keinen Einblick in den Inhalt der Stimmzettel.
* **Wahlberechtigter**: füllt den Stimmzettel aus und schickt ihn verschlüsselt an den Wahlausschuss bzw. Verwaltung zurück

## Ablauf

### [[ Vorbereitung | Vorbereitung-der-Wahl ]]

* Der **Wahlausschuss** erstellt ein [[GPG Schlüsselpaar|Vorbereitung-der-Wahl ]] sowie den Stimmzettel (`wahl.ini`).
  Der öffentliche Schlüssel wird zusammen mit der `wahl.ini`-Datei und den Binärdateien in eine Datei mit der Endung
  `.wahl` zusammengepackt. Der private Schlüssel wird an einem sicheren Ort verwahrt, auf den nur der Wahlausschuss
  Zugriff hat.

* Die .wahl-Datei wird auf einen Webserver geladen, so dass sie aus dem Internet heruntergeladen werden kann. Die
  Download-URL wird in eine Datei mit der Endung `.wahlurl` geschrieben.

* Der **Wahlausschuss** übergibt die .wahlurl-Datei, einen leeren Stimmzettel und den öffentlichen Schlüssel an die Verwaltung.

### [[ Durchführung | Durchführung-der-Wahl ]]

* Die **Verwaltung** verschickt die Wahlbenachrichtigung zusammen mit der .wahlurl-Datei, dem leeren Stimmzettel und
  dem öffentlichen Schlüssel an alle Wahlberechtigten. Die letzten beiden Dateien werden für die manuelle
  Verschlüsselung benötigt.

* Der **Wahlberechtigte** [[ öffnet die .wahlurl-Datei | Bedienung-der-Digitalen-Briefwahl-Anwendung ]], füllt den Stimmzettel
  aus und verschlüsselte den ausgefüllten Stimmzettel mittels des öffentlichen Schlüssels des Wahlausschusses. Die so erzeugte
  Datei wird als Email-Anhang an die Verwaltung geschickt.

* Die **Verwaltung** nimmt die Email in Empfang, prüft die Wahlberechtigung des Absenders und speichert den
  verschlüsselten Anhang in einem Verzeichnis ab, auf das der Wahlausschuss Zugriff hat. Da die Digitale Briefwahl
  Anwendung einen zufälligen Dateinamen erzeugt, ist eine Zuordnung von Stimmzettel zum Wähler nicht möglich.

### [[ Auszählung der Stimmzettel | Auszählung-der-Stimmzettel ]]

* Nach Ablauf der Wahl [[entschlüsselt|Auszählung-der-Stimmzettel]] der **Wahlausschuss** die verschlüsselten Stimmzettel mit Hilfe seines privaten
  Schlüssels und zählt die Stimmen.
