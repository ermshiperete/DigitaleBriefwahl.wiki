Die Digitale Briefwahl-Anwendung besteht aus mehreren Teilen:

- einem Launcher, der vom Wähler einmalig installiert werden muss,
- einer Datei mit der Endung `.wahlurl`, die die URL enthält, unter der der Stimmzettel heruntergeladen werden kann,
- sowie dem eigentlichen Stimmzettel (Datei mit der Endung `.wahl`).

Die `.wahlurl`-Datei kann vom Wahlausschuss als Anhang einer Email verschickt werden.

Die Installation des Launchers ist abhängig vom verwendeten Betriebssystem:

- [Windows](#windows)
- [Linux](#ubuntuwasta-linux)
- [Mac OS X](#mac-os-x)

## Windows

Auf der [GitHub Release-Seite](https://github.com/ermshiperete/DigitaleBriefwahl/releases/latest) die neueste Version
des Launchers herunterladen (`DigitaleBriefwahl.Launcher-*-Setup.exe`, also z.B. `DigitaleBriefwahl.Launcher-0.3.2-Setup.exe`)
und ausführen. Die Installation erfolgt in einem schwarzen Terminal-Fenster, das nach der Installation mittels
der "Enter"-Taste geschlossen werden kann.

[[ img/WindowsInstalled.png ]]

## Ubuntu/Wasta-Linux

Unter https://launchpad.net/~ermshiperete/+archive/ubuntu/digitale-briefwahl ist ein Installationspaket verfügbar.
Dazu muss zuerst das Launchpad PPA zum System hinzugefügt werden. Anschliessend kann der Briefwahl-Launcher
installiert werden. Dazu die folgenden Befehle in einem Terminalfenster ausführen:

``` Shell
sudo add-apt-repository ppa:ermshiperete/digitale-briefwahl
sudo apt-get update
sudo apt-get install digitale-briefwahl
```

Die Digitale Briefwahl benötigt ein aktuelles Mono. Falls das nicht bereits auf dem System installiert ist (z.B. weil
bereits andere SIL Software installiert ist), muss noch das SIL package repository installiert werden. Dazu den Anweisungen unter http://packages.sil.org/ folgen (Lediglich der Schritt "Enable access to SIL software" muss ausgeführt werden. Die Installation von Mono erfolgt dann automatisch mit der Installation
der Digitalen Briefwahl).

**Hinweis:** Falls später beim Abschicken des Wahlzettels eine Fehlermeldung kommt, dass Thunderbird bereits
ausgeführt wird, kann man versuchen, das Default Email-Programm neu zu setzten: In den System-Einstellungen die Kategorie
_Details_ wählen, dann im Tab _Default Applications_ unter Email "Thunderbird Email" auswählen (selbst wenn das der einzige
verfügbare Eintrag ist). In mindestens einem Fall hat das geholfen.

### Andere Linux-Distributionen

Unter dem [Launchpad-Link](https://launchpad.net/~ermshiperete/+archive/ubuntu/digitale-briefwahl) sind Pakete im
`*.deb`-Format verfügbar. Es gibt verschiedene Tools, die diese in andere Format konvertieren können. Andernfalls
sind die `*.deb`-Dateien im Prinzip einfach Zip-Dateien, die entpackt werden können. Allerdings müssen dann die
Abhängigkeiten von Hand installiert werden: es muss ein Mono > 5 installiert sein
(http://www.mono-project.com/download/stable/).

## Mac OS X

Auf der [GitHub Release-Seite](https://github.com/ermshiperete/DigitaleBriefwahl/releases/latest) die neueste Version des Launchers herunterladen
(`DigitaleBriefwahl.Launcher.Mac-*.pkg`, also z.B. `DigitaleBriefwahl.Launcher.Mac-0.3.2.pkg`). Anschließend im Kontext-Menü der Datei (Ctrl-Klick)
"Open" auswählen. Dies öffnet eine Warnung weil der Launcher nicht signiert ist. Mittels des "Open"-Buttons kann das Installationsprogramm
für den Launcher jedoch gestart werden.

[[ img/MacInstaller.png ]]

Außerdem muss das [Mono Framework](http://www.mono-project.com/download/stable/) (Version > 5) installiert sein bzw. werden.

**ACHTUNG:** Falls das Mono Framework nicht installiert ist, kommt beim Aufruf der Digitalen Briefwahl
eine Meldung, die die Möglichkeit zum Herunterladen gibt. Allerdings funktioniert der dabei hinterlegte
Link nicht, es öffnet sich ein Browser-Fenster mit einer Fehlermeldung. Deshalb bitte das Mono Framework
von http://www.mono-project.com/download/stable/ herunterladen und installieren!

Weiter mit: [[ Bedienung der Digitalen Briefwahl Anwendung | Bedienung-der-Digitalen-Briefwahl-Anwendung ]]