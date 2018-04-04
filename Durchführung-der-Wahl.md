* Der Wahlausschuss verschickt die .wahlurl-Datei sowie einen leeren Stimmzettel und der öffentliche Schlüssel
  für die manuelle Verschlüsselung an alle Wahlberechtigten.

  **Hinweis:** Neben der .wahlurl-Datei sollte auch der öffentliche Schlüssel sowie der Stimmzettel mitgeschickt
  werden - letztere für diejenigen Personen, die den Stimmzettel
  [[ manuell verschlüsseln | Manuelle-Verschlüsselung-des-Stimmzettels ]] wollen.

  **Hinweis 2:** Bitte in der Email einen Link auf das [Wiki](https://github.com/ermshiperete/DigitaleBriefwahl/wiki/Installation)
  einfügen, damit die Wähler bei Problemen erst einmal dort nach Hilfe suchen können.

  **Hinweis 3:** Es ist möglich, die .wahl-Datei manuell vom Webserver herunterzuladen, falls beispielsweise
  nicht immer eine Internetverbindung besteht. Statt der .wahlurl-Datei kann dann die .wahl-Datei
  aufgerufen werden.

* Der Wahlberechtigte [[ installiert | Installation ]] einmalig die Launcher-Anwendung. Dies kann schon vor
  der eigentlich Wahl geschehen.

* Der Wahlberechtigte [[ öffnet die .wahlurl-Datei im Email-Anhang | Bedienung-der-Digitalen-Briefwahl-Anwendung ]],
  füllt den Stimmzettel aus und verschlüsselt den ausgefüllten Stimmzettel mittels des öffentlichen Schlüssels des
  Wahlausschusses. Die so erzeugte Datei wird als Email-Anhang an die Verwaltung geschickt.

* Die Verwaltung nimmt die Email in Empfang, prüft die Wahlberechtigung des Absenders und speichert den
  verschlüsselten Anhang in einem Verzeichnis ab, auf das der Wahlausschuss Zugriff hat.

  Dabei ist es wichtig, dass der von der Digitalen Briefwahl Anwendung erzeugte zufällige Dateiname beibehalten wird,
  damit eine Zuordnung zwischen Stimmzettel und Wähler nicht möglich ist.

[[ Weiter mit: Installation | Installation ]]
