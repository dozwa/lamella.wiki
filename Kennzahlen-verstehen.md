# Kennzahlen verstehen

> **Kurz gesagt**
> - Die Kennzahlen auf der Seite einer Stufe sagen, **wie einig sich das Team war**. Sie erscheinen, sobald die Stufe entblindet ist und mindestens 10 Einträge doppelt bewertet sind.
> - **Prozent** ist leicht zu lesen, überschätzt die Einigkeit aber, wenn fast alles ausgeschlossen wird. Darum zeigt die App daneben **Kappa**, **PABAK** und **Alpha**.
> - Jede Zahl hat ein **Konfidenzintervall**. Ist es breit, sagt die Zahl wenig.

![Die Seite einer Screening-Stufe](images/stufe.png)

## Wofür die Zahlen da sind

Im Screening sollen alle die Kriterien gleich verstehen. Ob das gelingt, zeigt die Übereinstimmung: Wie oft haben zwei Personen, die denselben Eintrag gesehen haben, gleich entschieden? Besonders im **Pilot** ist das wichtig: Ist die Übereinstimmung zu niedrig, schärft das Team die Kriterien, bevor alle Einträge drankommen.

## Die Kennzahlen

| Kennzahl | Was sie sagt | Wie lesen |
|---|---|---|
| **Übereinstimmung in Prozent** | Anteil der Einträge, bei denen alle gleich entschieden haben | 80 % heißt: bei 8 von 10 Einträgen einig |
| **Cohens Kappa** | Einigkeit zwischen zwei Personen, bereinigt um die Einigkeit, die schon durch Zufall entstünde | 1 = immer einig, 0 = nicht besser als Zufall, unter 0 = seltener einig als durch Zufall |
| **PABAK** | Kappa, bereinigt um eine schiefe Verteilung (etwa 95 % Ausschlüsse) | steht neben Kappa; liegen beide weit auseinander, siehe unten |
| **Fleiss' Kappa** | wie Cohens Kappa, für mehr als zwei Personen zusammen | wie Kappa |
| **Krippendorffs Alpha** | Einigkeit über alle Personen, auch wenn nicht jede jeden Eintrag gesehen hat | wie Kappa; ab 0,80 gilt sie meist als verlässlich, ab 0,67 als vorläufig |

Bei mehr als zwei Personen zeigt die App Cohens Kappa und PABAK **für jedes Paar**. So siehst du, ob eine einzelne Person die Kriterien anders versteht als die anderen.

### Was ist ein guter Wert?

Es gibt keine feste Grenze, die für jedes Review gilt. Häufig zitiert wird die Einteilung von Landis und Koch (1977) für Kappa:

| Kappa | Einigkeit |
|---|---|
| unter 0 | schlechter als Zufall |
| 0 bis 0,20 | gering |
| 0,21 bis 0,40 | ausreichend |
| 0,41 bis 0,60 | mittel |
| 0,61 bis 0,80 | beträchtlich |
| über 0,80 | fast vollständig |

Die Vorlagen setzen ihre eigenen Schwellen: im JBI Scoping Review etwa 75 % Übereinstimmung im Pilot, im Rapid Review ein Cohens Kappa von mindestens 0,80. Welche Schwelle eine Station verlangt, steht an der Station; die Leitung kann sie in der Tabelle der Regeln ändern.

### Hohe Prozent, niedriges Kappa

Ein häufiger Fall im Screening: 95 % Übereinstimmung, aber ein Kappa von 0,3. Das ist kein Fehler. Werden fast alle Einträge ausgeschlossen, sind sich zwei Personen schon durch Zufall fast immer einig. Kappa zieht diesen Anteil ab und schaut, wie einig ihr euch bei den **wenigen Einschlüssen** wart, und genau die zählen. PABAK zeigt, wie die Einigkeit ohne die schiefe Verteilung aussähe.

Liegen Kappa und PABAK weit auseinander, sieh dir die Einträge an, bei denen ihr uneinig wart: Meist sind es die, um die es im Review geht.

## Das Konfidenzintervall

Hinter jeder Zahl steht ein Bereich, etwa „0,72 (0,55–0,86)“. Er sagt: Mit diesen Einträgen liegt der wahre Wert mit 95 % Sicherheit in diesem Bereich. Die App berechnet ihn mit einem Bootstrap: Sie zieht viele Male zufällig aus euren Einträgen und rechnet neu. Der Startwert des Zufalls steht im Bericht, damit andere es nachrechnen können.

- **Breit** ist das Intervall, wenn wenige Einträge doppelt bewertet sind. Dann sagt die Zahl allein wenig.
- **Unter 10 doppelt bewerteten Einträgen** zeigt die App gar keine Kennzahl, sondern „zu wenige Fälle“.
- Ein Gate kann statt der Zahl die **untere Grenze** des Intervalls verlangen. Dann besteht es nur, wenn die Einigkeit auch im ungünstigen Fall reicht. Das steht an der Station.

## Wenn das Gate nicht besteht

Hängt ein Gate an einer Kennzahl, steht sie auf der Seite der Stufe zuerst, mit der Anforderung daneben. Beim Schließen der Stufe wertet die App sie aus. Besteht das Gate nicht:

1. Seht euch die Einträge an, bei denen ihr uneinig wart, und sprecht über die Gründe.
2. Schärft die Kriterien und veröffentlicht sie als neue Version.
3. Öffnet eine weitere Runde des Piloten mit einer neuen Stichprobe.

Die Leitung kann das Gate auch mit Begründung übersteuern. Der Bericht nennt das.

## Weitere Zahlen

- **Stopptest der Relevanzsortierung:** sagt, wie viele der passenden Einträge mit 95 % Sicherheit mindestens gefunden sind. Er entscheidet nichts. Siehe [Screening](Screening#relevanzsortierung).
- **KI-Auswertung:** wie oft die Vorschläge einer KI mit den Entscheidungen des Teams übereinstimmten (Sensitivität, Spezifität, Kappa). Siehe [[KI einrichten und nutzen|KI-einrichten-und-nutzen]].
- **Sensitivität der Auswahlregel:** wie viele Einträge anders ausgegangen wären, hätte eine andere Auswahlregel gegolten. Sie steht im Bericht.
