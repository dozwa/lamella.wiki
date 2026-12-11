# Bericht, Registrierung und Reproduktionspaket

> **Kurz gesagt**
> - Der Bericht wird bei jedem Öffnen **aus dem Log berechnet**. Nichts davon ist gespeichert oder von Hand eingetragen.
> - Entscheidungen einer verblindeten Stufe erscheinen nirgends.
> - Das Reproduktionspaket ist für ein Repositorium gedacht und enthält weder Namen noch Abstracts.

## Der Bericht

![Der Bereich Bericht mit dem Flussdiagramm](images/bericht.png)

| Teil | Inhalt |
|---|---|
| Flussdiagramm | nach PRISMA; als SVG oder PNG. Sind in einer Ebene noch Einträge offen, steht dort etwa „48 zugeteilt, 30 entschieden, noch offen: 18“; nach „Sichtung beenden“ zählt der Rest als „nicht gesichtet“ |
| Methodentext | Suche, Auswahl, Übereinstimmung, Extraktion, Bewertung, KI-Nutzung, Abweichungen; als Markdown |
| Suchanhang | jede Suche mit Suchstring, Datum und Treffern |
| Tabelle der eingeschlossenen Quellen | CSV |
| ausgeschlossene Volltexte | mit Grund, CSV |
| eingeschlossene Quellen | RIS, für die Literaturverwaltung |
| Checkliste | PRISMA-ScR, PRISMA 2020, PRIOR oder ENTREQ, mit Status je Punkt |
| Abweichungen vom Protokoll | was sich nach der Registrierung geändert hat |
| Glossar | die Begriffe des Reviews |

Dazu je nach Review: Kritische Bewertung als Ampelgrafik und je Domäne, Überschneidung der Primärstudien (Umbrella Review; ähnlich geschriebene Primärstudien nennt der Bericht, bis ihre Bezeichnungen im Abgleich angeglichen sind), Befunde (qualitativ), KI-Auswertung, Sensitivität der Auswahlregel, Rückzüge.

- **Meta-Aggregation** (qualitative Reviews, nach JBI): Die Leitung fasst abgeglichene Befunde zu Kategorien und Kategorien zu synthetisierten Befunden zusammen, jeweils mit der Glaubwürdigkeit (U/C/NS) der enthaltenen Befunde. Nicht gestützte Befunde (NS) gehen nicht in die Synthese ein. Der Methodentext nennt das Ergebnis, `meta-aggregation.csv` enthält die Zuordnung.
- **Zeitleiste und Häufigkeiten:** Nennt ein Feld des Formulars unter „Auswertung“ eine Zeitleiste, zeigt der Bericht die abgeglichenen Quellen nach Jahr mit hervorgehobenen Wendepunkten (`zeitleiste.svg`, auch als PNG). Bei Auswahlfeldern, deren Auswertung eine Häufigkeit nennt, zeigt er die Häufigkeit je Kategorie. Beides steht auch im Methodentext; so arbeitet vor allem die Vorlage „State of the Art“.

Die Checkliste meldet die Punkte zur Tabelle erst als erfüllt, wenn alle eingeschlossenen Quellen extrahiert und abgeglichen sind, und nennt bis dahin, wie viele es schon sind.

Die **Ausgabesprache** (Deutsch oder Englisch) wählst du über dem Diagramm. Sie übersetzt die Texte der App; was ihr selbst geschrieben habt, bleibt, wie es ist.

Der Methodentext ist eine Vorlage. Ob er vollständig ist und den Anforderungen der Zeitschrift genügt, prüfst du selbst.

## Registrierung

Der Bereich **Registrierung** führt durch die 65 Punkte des OSF-Formulars für Systematic Reviews. Zu jedem Punkt macht die App einen Vorschlag aus dem Review; du schreibst deinen eigenen Text dazu.

- Der Export ist eine Markdown-Datei. **Die App reicht nichts ein.** Du registrierst selbst.
- **PROSPERO:** Im Schritt „Einreichen“ stehen unter „Für PROSPERO“ dieselben Texte nach den Pflichtfeldern von PROSPERO geordnet, je Feld zum Kopieren. Die Markdown-Datei hat dafür einen eigenen Abschnitt.
- Danach hältst du mit „Registrierung festhalten“ Register, Kennung und Datum fest. Die App prüft die Kennung (PROSPERO: „CRD“ und 11 Ziffern; OSF: fünf Zeichen, auch als Adresse oder DOI) und fragt nach, wenn noch Felder ohne Text sind. Von diesem Zeitpunkt an zählt jede Änderung an Kriterien, Suche, Ablauf oder Formular als **Abweichung** und erscheint im Bericht.
- **„Aus OSF einlesen“** übernimmt die Texte einer schon vorhandenen, öffentlichen Registrierung.

## Rückzüge und Korrekturen

Am Ende des Bereichs **Quellen** prüft die Leitung die DOIs der eingeschlossenen Quellen bei Crossref auf Rückzüge, Korrekturen und Bedenken. Zu jedem schweren Fall hält sie mit Begründung fest: bleibt, wird beiseitegelegt oder trifft nicht zu. In den meisten Vorlagen öffnet sich der Bericht erst danach.

## Reproduktionspaket

Am Ende des Berichts erstellt die Leitung das **Reproduktionspaket**: einen Ordner mit allen Ereignissen des Logs, den Berichtsdateien, einer README und Metadaten.

- **Keine Namen, keine Abstracts.** Personen erscheinen nur mit pseudonymer Kennung und dem Fingerabdruck ihres Schlüssels.
- Wer das Team kennt, kann Kennungen unter Umständen Personen zuordnen. Klärt im Team, ob das für euch in Ordnung ist.
- Solange eine Stufe verblindet ist, gibt es kein Paket.
- Andere prüfen das Paket mit dem Prüfwerkzeug. Siehe [[Nachweis|Nachweis]].
