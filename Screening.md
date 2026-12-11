# Screening

> **Kurz gesagt**
> - Die Leitung öffnet eine **Stufe**. Ihre Regeln stehen danach fest.
> - Du entscheidest mit **I** (Include), **E** (Exclude) oder **M** (Maybe); den Ausschlussgrund wählst du mit **1** bis **9**.
> - Solange eine Stufe **verblindet** ist, siehst du nur deine eigenen Stimmen.

## Die Seite einer Stufe

![Die Seite einer Screening-Stufe](images/stufe.png)

Die Seite zeigt deinen Fortschritt, die Verteilung der Entscheidungen und, sobald die Stufe entblindet ist, die Übereinstimmung mit Konfidenzintervall (Prozent, Cohens Kappa mit PABAK, Fleiss, Krippendorffs Alpha).

Knöpfe der Leitung:

| Knopf | Wirkung |
|---|---|
| Entblinden | alle sehen alle Stimmen; Konflikte werden sichtbar |
| Regeln ändern | Auswahlregel, Stimmen, Konfliktregel und Prüfung einer offenen Runde ändern, mit Begründung |
| Schließen | wertet das Gate der Station aus. Danach lässt sich nichts mehr klären. |
| CSV, JSON | Entscheidungen der Stufe ausgeben (nicht, solange sie verblindet ist) |

## Screenen

![Die Screening-Seite mit Liste, Eintrag und Kriterien](images/screening.png)

Links die Liste, in der Mitte der Eintrag, rechts die Kriterien der Stufe.

| Taste | Wirkung |
|---|---|
| `I` | Include |
| `E` | Exclude |
| `M` | Maybe (wenn die Stufe es erlaubt) |
| `1` bis `9` | Ausschlussgrund |
| `A` | KI-Vorschlag anfordern (wenn eingerichtet) |
| `F` | Fokusmodus: nur der Eintrag, Vollbild |
| `Esc` | Fokusmodus verlassen |

Die Buchstaben lassen sich in den Einstellungen ändern; die Ziffern und `Esc` sind fest.

- **Ausschlussgrund:** Verlangt die Stufe einen Grund (etwa im Volltext-Screening), braucht jeder Ausschluss genau einen Hauptgrund.
- **Zur Klärung:** markiert einen Eintrag, den du nicht entscheiden kannst.
- **Eine Stimme ändern:** einfach neu entscheiden, solange die Stufe offen ist. Die frühere Stimme bleibt im Log, es gilt die letzte.
- **Liste filtern:** nach Entscheidung, Schlagwort, Suchtext, Reihenfolge und Teilmenge. Solange die Stufe verblindet ist, sind die Filter für Konflikte und fremde Stimmen gesperrt.

## Konflikte klären

Nach dem Entblinden zeigt der Filter „Konflikt“ die Einträge mit widersprüchlichen Stimmen. Wie sie gelöst werden, legt die Konfliktregel fest:

- **Diskussion:** Eine Person, die abgestimmt hat, hält das Ergebnis als Konsens fest.
- **Dritte Person:** Jemand, der zu diesem Eintrag nicht abgestimmt hat, entscheidet.
- **Entscheid der Leitung:** für einen einzelnen Eintrag, immer mit Begründung.

Außer in Stichproben-Stufen wie dem Pilot lässt sich eine Stufe erst schließen, wenn kein Konflikt mehr offen ist.

## Auswahlregeln

| Regel | Bedeutung |
|---|---|
| einstimmig | alle Stimmen müssen übereinstimmen, sonst Konflikt |
| liberal | ein Include genügt |
| eine Person mit Prüfung | eine Person entscheidet; eine zweite prüft eine festgelegte Menge, in der Regel die Ausschlüsse |

## Teilmengen

Die Leitung kann eine Stufe in Teilmengen aufteilen (zufällig mit Seed, nach Titel, Autor, Jahr oder Position) und Personen zuweisen. Eine Teilmenge bestimmt nur, was dir angeboten wird; eine Stimme außerhalb bleibt gültig.

## Relevanzsortierung

Die Leitung kann auf der Seite einer Screening-Stufe die **Relevanzsortierung** einschalten. Dann zeigt die Liste beim Screening zuerst, was nach den bisherigen Entscheidungen am ehesten relevant aussieht; „Nächster Eintrag“ folgt dieser Reihenfolge. Das Verfahren entspricht dem Standardmodell von ASReview (ELAS u5): Aus Titel und Abstract lernt eine lineare SVM nach jeder Entscheidung neu. Vor dem ersten Ein- und Ausschluss sortieren die Schlagwörter für den Einschluss samt Synonymen aus dem Begriffsverzeichnis.

- **Sie schließt nichts aus.** Jeder Eintrag bleibt in der Liste und braucht wie sonst seine Stimmen.
- **Verblindet** lernt die Sortierung jeder Person nur aus deren eigenen Stimmen; sie verrät nichts über die anderen.
- **Aufhören:** Unter „Relevanzsortierung“ steht, wie viele relevante Einträge mit 95 % Konfidenz mindestens gefunden sind (Test nach Callaghan & Müller-Hansen 2020). Ausschlüsse in Folge sind nur ein Hinweis. Ob vorzeitig aufgehört wird, entscheidet die Leitung.
- Der **Methodentext** nennt Verfahren, Werte und Seed.

Zwei Verfahren stehen zur Wahl:

- **klassisch (Wörter):** wie oben, schnell und ohne KI.
- **semantisch (Wörter und Bedeutung):** zusätzlich Bedeutungsvektoren eines Modells (wie ASReview ELAS h5), damit auch anders formulierte, passende Einträge nach vorn rücken. Jede Person berechnet die Vektoren einmal mit „Berechnen“ über ihren KI-Zugang aus den Einstellungen, am besten ein lokales Ollama: `ollama pull mxbai-embed-large`. Dabei gehen Titel und Abstract an diesen Zugang; die Vektoren bleiben auf dem Rechner. Bis alle berechnet sind, sortiert die Liste klassisch. Schaltet die Leitung KI-Funktionen für das Review aus, gibt es dieses Verfahren nicht.
- **KI-Vorwissen (Wörter und Bewertung durch die KI):** Die Leitung lässt mit „Bewerten lassen“ jeden Eintrag einmal von ihrer KI nach Titel, Abstract und Kriterien bewerten (0 bis 19, lokal etwa ein bis sechs Sekunden je Eintrag). Die Zahlen stehen im Log und gehen mit dem Paket an alle. Sie ordnen die Liste, bis der erste Eintrag eingeschlossen ist; danach zählen sie weiter mit, solange sie zu den bisherigen Entscheidungen passen (sonst lernt die Sortierung wie „klassisch“). Am besten bewertete in Simulationen das kleine lokale Modell `qwen3.5:4b`, in etwa einer halben Sekunde je Eintrag. Eine Bewertung ist nie eine Stimme.

## Pilot

Der Pilot ist eine Stichprobe. Sein Gate verlangt eine Mindestübereinstimmung (in der JBI-Vorlage 75 %). Wird sie verfehlt: Kriterien schärfen, neue Version veröffentlichen, weitere Runde mit neuer Stichprobe öffnen.
