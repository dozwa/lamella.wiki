# Messungen

> **Kurz gesagt**
> - Dublettenerkennung und Relevanzsortierung sind an öffentlichen Datensätzen mit bekannter Antwort gemessen.
> - Dubletten: In fünf Datensätzen von ASySD findet Lamella mit „Standard“ 93 % der Dubletten von selbst (exakt oder „sicher“), mit den geprüften Paaren 99,3 %. Verloren gehen 15 von 114.033 Studien.
> - Relevanzsortierung: Sie rechnet genau wie ASReview (gleiche Reihenfolge in allen 25 Läufen) und spart im Mittel 60 % der Sichtung bis 95 % der Einschlüsse.

Diese Seite sagt, wie gut zwei Verfahren in Lamella arbeiten und wie man es nachrechnet. Die Zahlen gelten für Version 0.6.0 (Dubletten) und für die Sortierverfahren mit den genannten Versionen; eine andere Version kann anders rechnen und nennt das im Methodentext.

## Dublettenerkennung

### Datensätze

Die fünf gelabelten Datensätze aus Hair et al. 2023 (*BMC Biology* 21:189, Daten auf OSF unter [osf.io/c9evs](https://osf.io/c9evs/), CC BY 4.0). Jeder Eintrag trägt eine Gruppe: Einträge derselben Gruppe sind derselbe Artikel.

| Datensatz | Einträge | Studien | Dubletten |
|---|---|---|---|
| Diabetes | 1.845 | 584 | 1.261 |
| Neuroimaging | 3.438 | 2.140 | 1.298 |
| Cardiac | 8.948 | 5.418 | 3.530 |
| SRSR | 53.001 | 36.146 | 16.855 |
| Depression | 79.880 | 69.745 | 10.135 |

### Wie gemessen wurde

Die Einträge laufen durch dieselbe Kette wie in der App: erst der exakte Abgleich des Imports, dann die Vorschläge nach der jeweiligen Einstellung. Gezählt wird wie bei ASySD je Eintrag:

- **Sensitivität:** Anteil der Dubletten, die entfernt werden.
- **Spezifität:** Anteil der Studien, von denen ein Eintrag bleibt. Eine verlorene Studie ist der schwerere Fehler: Sie fehlt dem Review ganz.

Zwei Fälle: Die Leitung bestätigt nur die **sicheren** Paare gesammelt, oder sie entscheidet zusätzlich jedes Paar **zum Prüfen** richtig. Der zweite Fall ist die Obergrenze; die Zahl dieser Paare ist der Aufwand.

Die Autoren stehen in den Datensätzen zusammengeschrieben („Adeli K.Lewis G. F.“) und wurden in die Form eines RIS-Imports gebracht („Adeli, K.; Lewis, G. F.“). Danach liefen die Einträge als RIS-Datei, wie eine Datenbank sie ausgibt (ein `AU` je Autor, Seiten als `SP` und `EP`), durch den echten Import der App. Das Ergebnis war Zahl für Zahl dasselbe wie beim direkten Abgleich; der Import brauchte 0,1 s für 1.845 Einträge und 3,1 s für 79.880.

### Der exakte Abgleich beim Import

Die Messung hat einen Fehler aufgedeckt: Eine gleiche DOI galt bisher allein als exakte Dublette. Kongressbände vergeben aber oft eine DOI für alle Abstracts eines Supplements, und aktualisierte Cochrane-Reviews behalten ihre DOI. Ab Version 0.6.0 legt der Import nur zusammen, wenn nichts widerspricht (anderer Titel, Jahre mehr als eines auseinander, andere erste Seite).

| Datensatz | vorher verloren | ab 0.6.0 verloren | Sensitivität des Imports |
|---|---|---|---|
| Diabetes | 22 | 0 | 0,898 |
| Neuroimaging | 9 | 2 | 0,897 |
| Cardiac | 118 | 0 | 0,733 |
| SRSR | 267 | 2 | 0,924 |
| Depression | 29 | 3 | 0,351 |
| **zusammen** | **445** | **7** | |

### Ergebnis mit „Standard“

| Datensatz | sicher (davon falsch) | zum Prüfen (davon Dubletten) | nur sichere: Sensitivität | mit geprüften: Sensitivität | Spezifität | Zeit |
|---|---|---|---|---|---|---|
| Diabetes | 89 (0) | 71 (45) | 0,967 | 0,998 | 1,0000 | 25 ms |
| Neuroimaging | 66 (0) | 76 (55) | 0,947 | 0,986 | 0,9991 | 68 ms |
| Cardiac | 461 (0) | 561 (443) | 0,863 | 0,988 | 1,0000 | 224 ms |
| SRSR | 543 (1) | 981 (667) | 0,955 | 0,992 | 0,9999 | 1,6 s |
| Depression | 5.618 (7) | 2.464 (1.176) | 0,904 | 0,995 | 0,9999 | 2,2 s |

Alle fünf zusammen: Sensitivität 0,930 mit den sicheren Paaren allein, 0,993 mit den geprüften; Spezifität 0,9999 (15 von 114.033 Studien verloren: 7 beim Import, 8 durch falsche sichere Paare). Zum Vergleich berichten Hair et al. für die automatische Entfernung von ASySD eine Sensitivität von 0,973 und eine Spezifität von 0,999. Lamella entfernt nie selbst; die Leitung bestätigt die sicheren Paare und entscheidet die übrigen.

Von den 8 falschen „sicheren“ Paaren sind 7 Paare mit gleichem Titel, gleichen Autoren, gleicher Zeitschrift, gleichem Band und gleicher Seite, die nach Augenschein derselbe Artikel und im Goldstandard getrennt sind; eines sind zwei Versionen eines Cochrane-Reviews aus demselben Jahr, von denen nur eine eine DOI trägt. Versionen eines Cochrane-Reviews aus verschiedenen Jahren stuft Lamella nie als sicher ein; vorher waren das 4 weitere falsche Paare.

**Nachgemessen mit Version 0.6.3** (Verfahren Version 2: strengerer exakter Abgleich beim Import, Initialen wie „Müller AB“ richtig gelesen), alter und neuer Stand auf derselben Eingabe. Weil die CSV-Dateien dafür neu umgewandelt wurden, sind die absoluten Zahlen nicht dieselben wie in den Tabellen hier; verglichen wird nur alt gegen neu. Mit „Standard“ gehen 5 statt 9 Studien verloren, beim Import 2 statt 7. Die Sensitivität ändert sich je Datensatz um höchstens 0,004; zum Prüfen kommen 1 % mehr Paare. In Depression ist ein falsches sicheres Paar mehr (2 statt 1).

### Reihenfolge der Paare zum Prüfen

Die Paare zum Prüfen stehen nach dem, was die Felder für sie sagen: je Feld, das passt, ein Punkt mehr, je Feld, das dagegen spricht, zwei Punkte weniger; bei Gleichstand nach Titelähnlichkeit. Gemessen als AUC, also wie wahrscheinlich eine echte Dublette vor einem Nicht-Paar steht:

| Datensatz | nach Titelähnlichkeit | nach Feldern |
|---|---|---|
| Diabetes | 0,64–0,90 | 0,985–0,990 |
| Neuroimaging | 0,32–0,73 | 0,977–0,980 |
| Cardiac | 0,60–0,91 | 0,996–0,998 |
| SRSR | 0,48–0,69 | 0,946–0,952 |
| Depression | 0,76–0,96 | 0,955–0,976 |

(Spanne über die drei Einstellungen.) Wer die Liste von oben abarbeitet, entscheidet also zuerst fast nur Dubletten und weiter unten fast nur verschiedene Arbeiten.

### Die drei Einstellungen im Vergleich

Summen über alle fünf Datensätze:

| Einstellung | Schwellen (Vorschlag / sicher / Autoren) | nur sichere: Sensitivität | mit geprüften: Sensitivität | Paare zum Prüfen | Studien verloren |
|---|---|---|---|---|---|
| Vorsichtig | 90 / 97 / 75 % | 0,926 | 0,990 | 3.106 | 15 |
| Standard | 85 / 95 / 75 % | 0,930 | 0,993 | 4.153 | 15 |
| Gründlich | 75 / 95 / 65 % | 0,930 | 0,994 | 6.434 | 15 |

### Wie die Einstellungen gewählt wurden

Die Schwellen wurden an diesen Daten abgestimmt: ein Raster über 120 Kombinationen (Vorschlag ab 70 bis 90 %, sicher ab 90 bis 98 %, Autoren ab 50 bis 85 %), gerechnet auf allen fünf Datensätzen.

- **Sicher ab 95 %** ist der Knick: darunter mehr falsche sichere Paare (93 %: 10, 90 %: 16), darüber nur weniger gefundene Dubletten bei gleich vielen Fehlern. Die Schwelle für die Autoren macht hier kaum einen Unterschied.
- **Vorschläge:** Die Sensitivität mit geprüften Paaren steigt von 0,990 (ab 90 %) nur noch auf 0,994 (ab 70 %), der Aufwand dabei von 3.000 auf 10.000 Paare. Bei 85 % liegt der Knick.
- **Kreuzvalidierung:** Mit je einem Datensatz außen vor und einer festen Regel für den Knick fiel die Wahl in 4 von 5 Durchgängen auf „sicher ab 95 %“ und in 3 von 5 auf „Vorschlag ab 85 %“.
- Gegenüber den ersten Werten (vorsichtig 90 / 98 / 85, gründlich 80 / 95 / 65) ist „Vorsichtig“ in jedem einzelnen Datensatz gleich gut oder besser (mehr gefundene Dubletten, weniger Paare zum Prüfen, gleich viele Fehler); „Gründlich“ findet in jedem Datensatz etwas mehr Dubletten für 10 bis 28 % mehr Paare. „Vorsichtig“ lässt bei „sicher“ mit 97 % Abstand für Daten, die anders sind als diese fünf.

### Nachrechnen

Im Repository liegt das Beispiel `dedup_benchmark`:

```bash
cargo run -p ort-core --release --example dedup_benchmark -- [--ris] diabetes.json neuroimaging.json …
```

Eingabe ist je Datensatz eine JSON-Liste mit `gold`, `title`, `authors`, `year`, `journal`, `doi`, `abstract`, `volume`, `issue` und `pages`, umgewandelt aus den CSV-Dateien im Ordner `duplicates_labelled` des OSF-Projekts. Mit `--ris` liest die Messung daneben `diabetes.ris` usw. (dieselben Einträge, `ID` = Position in der Liste) über den Import der App.

## Relevanzsortierung

### Gegen ASReview

Lamella rechnet die Verfahren von ASReview 3.1 nach (ELAS u4 als „klassisch“ Version 1, ELAS u5 als Version 2). Geprüft auf fünf Datensätzen aus SYNERGY+ 4.0 (Appenzeller-Herzog 2019, Bos 2018, Hall 2011, Muthu 2020, Wolters 2018), je fünf Läufe mit denselben zwei Starteinträgen:

- Die TF-IDF-Merkmale stimmen überein (bei Muthu 2020 drei von 111.709 nicht: Wörter mit kombinierenden Zeichen trennt Rust anders als Python).
- Die Werte nach denselben Entscheidungen haben eine Rangkorrelation von 1,0.
- Alle 25 Läufe sichten in derselben Reihenfolge wie ASReview, für u4 wie für u5.
- Lamella braucht dafür etwa die halbe Zeit.

### Wie viel Sichtung gespart wird

Mittel der 25 Läufe. **WSS@95** ist der Anteil der Einträge, den man nicht sichten muss, um 95 % der Einschlüsse zu finden; **Recall nach 10 %** der Anteil der Einschlüsse, die nach einem Zehntel der Einträge gefunden sind (siehe [[Kennzahlen verstehen|Kennzahlen-verstehen]]).

| Verfahren | WSS@95 | Recall nach 10 % |
|---|---|---|
| klassisch, Version 1 (ELAS u4) | 0,569 | 0,64 |
| klassisch, Version 2 (ELAS u5) | 0,596 | 0,71 |
| semantisch (Vektoren von `mxbai-embed-large` über Ollama) | 0,607 | 0,77 |

„Semantisch“ ist je nach Datensatz deutlich besser oder etwas schlechter.

### KI-Vorwissen

Beim Verfahren „KI-Vorwissen“ bewertet ein Sprachmodell jeden Eintrag einmal vorab (lokal über Ollama gemessen).

- **Mistral 7B** (0,9 bis 1,7 s je Eintrag): Ohne Starteinträge kam der erste Einschluss im Mittel nach 7,6 statt 21,2 gesichteten Einträgen, bei gleichem WSS@95 (0,592 gegen 0,596).
- **Qwen 3.5 4B** (0,4 bis 0,8 s je Eintrag) trennt die Einschlüsse besser (AUC 0,68 bis 0,98 je Datensatz).
- **Version 2** nimmt die Bewertung als zusätzliche Spalte mit Gewicht 0,5 dazu, aber nur, solange sie die bisherigen Entscheidungen mit einer AUC von mindestens 0,70 trennt. Ergebnis: WSS@95 0,681 und Recall nach 10 % 0,76 mit Qwen 4B, 0,630 und 0,73 mit Mistral. Ohne diese Schwelle machten die Bewertungen des 7B-Modells die Sortierung schlechter.

### Nachrechnen

Das Beispiel `ranking_simulate` und das Skript `scripts/ranking-compare.py u4|u5` im Repository wiederholen den Vergleich mit ASReview. Den Test fürs Aufhören prüft ein von Hand gerechneter Wert der hypergeometrischen Verteilung.
