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
  Der öffentliche Schlüssel wird zusammen mit der `wahl.ini`-Datei und den Binärdateien zur `Wahl.exe`
  zusammengepackt. Der private Schlüssel wird an einem sicheren Ort verwahrt, auf den nur der Wahlausschuss Zugriff
  hat.

* Der **Wahlausschuss** übergibt die Datei `Wahl.exe` an die Verwaltung.

### [[ Durchführung | Durchführung-der-Wahl ]]

* Die **Verwaltung** verschickt die Wahlbenachrichtigung zusammen mit der `Wahl.exe` an alle Wahlberechtigten.

* Der **Wahlberechtigte** [[ ruft die Datei Wahl.exe | Bedienung-der-Digitalen-Briefwahl-Anwendung ]] auf, füllt den Stimmzettel aus und verschlüsselte den ausgefüllten
  Stimmzettel mittels des öffentlichen Schlüssels des Wahlausschusses. Die so erzeugte Datei wird als Email-Anhang an 
  die Verwaltung geschickt.

* Die **Verwaltung** nimmt die Email in Empfang, prüft die Wahlberechtigung des Absenders und speichert den
  verschlüsselten Anhang in einem Verzeichnis ab, auf das der Wahlausschuss Zugriff hat. Da die Digitale Briefwahl
  Anwendung einen zufälligen Dateinamen erzeugt, ist eine Zuordnung von Stimmzettel zum Wähler nicht möglich.

### [[ Auszählung der Stimmzettel | Auszählung-der-Stimmzettel ]]

* Nach Ablauf der Wahl [[entschlüsselt|Auszählung-der-Stimmzettel]] der **Wahlausschuss** die verschlüsselten Stimmzettel mit Hilfe seines privaten
  Schlüssels und zählt die Stimmen.
