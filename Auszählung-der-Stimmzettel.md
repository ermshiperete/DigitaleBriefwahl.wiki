Der Wahlausschuss erhält nach Abschluss der Wahl die verschlüsselten Stimmzettel. Diese können mit dem privaten Schlüssel entschlüsselt und die Stimmen anschließend gezählt werden.

## Entschlüsseln der Stimmzettel

Es empfiehlt sich aus Gründen der Übersichtlichkeit, die Stimmzettel in ein separates Verzeichnis zu entschlüsseln.

In gpg4win erfolgt das Entschlüsseln mittels des Menüpunkts File > Decrypt/Verify Files.

    gpg --decrypt-files *.gpg

Auf der Kommandozeile ist es nicht ohne weiteres möglich, ein Verzeichnis für die entschlüsselten Stimmzettel anzugeben.
Eine möglicher Workaround wäre, die verschlüsselten Dateien in das Ausgabeverzeichnis zu kopieren, dann dort zu entschlüsseln
und anschließend alle *.gpg-Dateien zu löschen.

## Auszählen der Stimmen

Die Dateien ohne *.gpg-Endung enthalten die entschlüsselten Stimmzettel, die ausgezählt werden können.