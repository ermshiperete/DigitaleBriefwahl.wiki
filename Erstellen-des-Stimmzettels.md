Der Stimmzettel wird durch eine Datei `wahl.ini` definiert (_Achtung: Kleinschreibung des Dateinamens ist notwendig, damit die Digitale Briefwahl auch unter Linux funktioniert_). Diese besteht aus verschiedenen Abschnitten, die die einzelnen Wahlen sowie die Kandidaten und die Anzahl der zu vergebenden Stimmen beschreiben.

	[Wahlen]
	Title=The big election 2017
	Wahl1=First Election
	Wahl2=Second Election
	Email=election@example.com
	PublicKey = 12345678.asc

	[First Election]
	Text=A short description of the election
	Typ=YesNo
	Stimmen=1
	Kandidat1=Mickey Mouse

	[Second Election]
	Text=Some description
	Typ=Weighted
	Stimmen=3
	ZwischentextVor1=The famous mouse
	Kandidat1=Mickey Mouse
	Kandidat2=Donald Duck
	LimitKandidat2=2-3
	Kandidat3=Dagobert Duck
	Kandidat4=Goofy

## Abschnitt für Allgemeine Festlegungen

Der Abschnitt [Wahlen] definiert allgemeine Einstellungen für die Digitale Briefwahl:

* `Title=` Titel der Wahl
* `Wahlx=` definiert die verschiedenen Wahlen, z.B. Geschäftsführer sowie Vorstand, die in dieser Wahl
  gewählt werden. Je Wahl muss ein Abschnitt in der `wahl.ini` vorhanden sein, der die Kandiaten auflistet.
  `x` muss fortlaufend von 1 an nummeriert werden.
* `Email=` die Email-Adresse, an die der ausgefüllte, verschlüsselte Stimmzettel gesendet wird
* `PublicKey=` Dateiname des öffentlichen Schlüssels, mit dem der ausgefüllte Stimmzettel verschlüsselt
  wird (siehe oben). Bitte Groß-/Kleinschreibung des Dateinamens beachten!

## Abschnitt für die Wahldefinition

* Der Abschnitt muss den selben Namen erhalten, der unter `Wahlx=` angegeben wurde.
* `Text=` erlaubt die Angabe von erläuterndem Text, der z.B. erläutert, was gewählt wird.
* `Typ=` legt die Art der Wahl fest. Mögliche Werte sind `YesNo` und `Weighted`. Bei `YesNo` werden alle
  Kandidaten aufgelistet mit jeweils der Auswahlmöglichkeit 'Ja', 'Nein' und 'Enthaltung'. `Weighted`
  wird für das Punktesystem verwendet, bei dem die Reihenfolge der Stimmen mit in die Stimmzählung
  eingeht. Entsprechend der Anzahl der abzugebenden Stimmen werden Auswahlfelder angezeigt, mit denen
  die Kandidaten gewählt werden können.
* `Stimmen=` legt die Anzahl der abzugebenden Stimmen fest.
* `KandidatX=` listet die Kandidaten auf. `X` wird dabei von 1 an inkrementiert. Je Feld sollte ein
  Name stehen.
* `LimitKandidatX=` hiermit können Einschränkungen für den Kandidaten `X` festgelegt werden, z.B. wenn
  er nur als Stellvertreter kandidiert. Als Wert des Feldes werden die Stimmen angegeben, für die der
  Kandidat zur Verfügung steht.
* `ZwischentextVorX=` wird vor Kandidate `X` bzw. vor der Stimme `X` angezeigt. Es kann damit als
  Zwischenüberschrift dienen.

[[ Weiter mit: Packen der DigitalenBriefwahl-Anwendung | Packen-der-DigitalenBriefwahl-Anwendung ]]