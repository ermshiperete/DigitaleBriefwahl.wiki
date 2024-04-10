Der Stimmzettel wird durch eine Datei `wahl.ini` definiert
(_Achtung: Kleinschreibung des Dateinamens ist notwendig, damit die Digitale Briefwahl auch unter Linux funktioniert_).
Diese besteht aus verschiedenen Abschnitten, die die einzelnen Wahlen sowie die Kandidaten und die Anzahl
der zu vergebenden Stimmen beschreiben.

	[Wahlen]
	Titel=Vereinswahlen 2017
	Wahl1=Geschäftsführer
	Wahl2=Vorstand
	Wahl3=Feldbeirat
	PublicKey=13D30BFB8207E55E.asc
	Email=wahl@example.com

	[Geschäftsführer]
	Text=Hiermit wähle ich als Geschäftsführer:
	Typ=YesNo
	Stimmen=1
	Kandidat1=Siegfried Siegreich

	[Vorstand]
	Text=Hiermit wähle ich folgende Person in den Vorstand:
	Typ=Weighted
	Stimmen=1
	Kandidat1=Max Mayer
	Kandidat2=Anton Anders
	Kandidat3=Gustav Graf

	[Feldbeirat]
	Text=Hiermit wähle ich folgende Personen in folgender Reihenfolge in den Feldbeirat:
	Typ=Weighted
	ZwischentextVor1=Mitglieder im Feldbeirat
	ZwischentextVor4=Stellvertreter
	Stimmen=6
	Kandidat1=Konrad Kunz
	Kandidat2=Heinrich Hinz*
	LimitKandidat2=4-6
	Kandidat3=Adelgunde Schmidt
	Kandidat4=Oskar Otto
	Kandidat5=Markus Müller
	Kandidat6=Franz Fern*
	LimitKandidat6=4-6
	Kandidat7=Nicole Nah
	Kandidat8=Ilse da Weg
	Kandidat9=Wolfgang Vonwo
	Kandidat10=Martin Luther*
	LimitKandidat10=4-6

## Abschnitt für Allgemeine Festlegungen

Der Abschnitt [Wahlen] definiert allgemeine Einstellungen für die Digitale Briefwahl:

* `Title=` Titel der Wahl
* `WahlX=` definiert die verschiedenen Wahlen, z.B. Geschäftsführer sowie Vorstand, die in dieser Wahl
  gewählt werden. Je Wahl muss ein Abschnitt in der `wahl.ini` vorhanden sein, der die Kandiaten auflistet.
  `X` muss fortlaufend von 1 an nummeriert werden.
* `Email=` die Email-Adresse, an die der ausgefüllte, verschlüsselte Stimmzettel gesendet wird
* `PublicKey=` Dateiname des öffentlichen Schlüssels, mit dem der ausgefüllte Stimmzettel verschlüsselt
  wird (siehe oben). Bitte Groß-/Kleinschreibung des Dateinamens beachten!

**Achtung:** Die Felder `Email=` und `PublicKey=` müssen unbedingt angepasst werden!

## Abschnitt für die Wahldefinition

* Der Abschnitt muss den selben Namen erhalten, der unter `Wahlx=` angegeben wurde.
* `Text=` erlaubt die Angabe von erläuterndem Text, der z.B. erläutert, was gewählt wird.
* `Typ=` legt die Art der Wahl fest. Mögliche Werte sind `YesNo` und `Weighted`. Bei `YesNo` werden alle
  Kandidaten aufgelistet mit jeweils der Auswahlmöglichkeit 'Ja', 'Nein' und 'Enthaltung'. `Weighted`
  wird für das Punktesystem verwendet, bei dem die Reihenfolge der Stimmen mit in die Stimmzählung
  eingeht. Entsprechend der Anzahl der abzugebenden Stimmen werden Auswahlfelder angezeigt, mit denen
  die Kandidaten gewählt werden können.
* `FehlendOk=` (optional, nur bei `Weighted`) legt fest, dass nicht ausgefüllte
  Felder OK sind. Dies ist dann wichtig, wenn weniger Kandidaten als zu vergebende
  Stimmen zur Verfügung stehen. Mögliche Werte sind `true` und `false`. Default
  ist `false`.
* `Stimmen=` legt die Anzahl der abzugebenden Stimmen fest.
* `KandidatX=` listet die Kandidaten auf. `X` wird dabei von 1 an inkrementiert. Je Feld sollte ein
  Name stehen.
* `LimitKandidatX=` hiermit können Einschränkungen für den Kandidaten `X` festgelegt werden, z.B. wenn
  er nur als Stellvertreter kandidiert. Als Wert des Feldes werden die Stimmen angegeben, für die der
  Kandidat zur Verfügung steht.

  **Hinweis:** es ist empfehlenswert, diese Kandidaten z.B. mit einem Sternchen (`*`) zu kennzeichnen.
* `ZwischentextVorX=` wird vor Kandidat `X` bzw. vor der Stimme `X` angezeigt. Es kann damit als
  Zwischenüberschrift dienen.

[[ Weiter mit: Packen der DigitalenBriefwahl-Anwendung | Packen-der-DigitalenBriefwahl-Anwendung ]]