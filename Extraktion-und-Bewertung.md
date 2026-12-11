# Extraktion und Bewertung

> **Kurz gesagt**
> - Die Leitung baut ein **Formular**, das Team bestätigt es nach einem Pilot.
> - Jede Person füllt das Formular je Quelle aus, neben dem Volltext. Unterschiede werden nach dem Entblinden abgeglichen.
> - Die kritische Bewertung läuft genauso, mit einem Bewertungsformular.

## Quellen bündeln

Im Bereich **Quellen** fasst die Leitung mehrere Einträge zu einer Quelle zusammen (etwa Protokoll und Ergebnisartikel derselben Studie), wählt den Haupteintrag und setzt die Quellenart. Ein Bündel zählt im Bericht einmal.

## Das Formular

Im Bereich **Formular**:

- Feldtypen: Text, ganze Zahl, Dezimalzahl, Auswahl, Mehrfachauswahl, Zitat und „Befund“ (mit Belegzitat, Seite und Glaubwürdigkeit, für qualitative Reviews).
- Ein **wiederholbarer Abschnitt** nimmt mehrere Einträge je Quelle auf, etwa je Arm oder je Endpunkt. Das erste Feld ist die Bezeichnung des Eintrags.
- Der **Hinweis zum Ausfüllen** darf mehrzeilig sein. Ein neues Feld lässt sich einem vorhandenen Abschnitt zuordnen.
- **Auswertung** sagt, wie ein Feld ausgewertet wird. Nennt sie bei einem Auswahlfeld eine Häufigkeit (etwa „Häufigkeit je Kategorie“), zeigt der Bericht die Häufigkeit je Kategorie; nennt sie „Zeitleiste“, entsteht im Bericht eine Zeitleiste der Quellen nach Jahr, ein Textfeld mit „Zeitleiste“ markiert dabei Wendepunkte. So arbeitet etwa die Vorlage „State of the Art“.
- **„Die Einträge sind Primärstudien (Überschneidungsmatrix)“** gibt es beim wiederholbaren Abschnitt nur in Umbrella Reviews und der freien Vorlage.
- **Bestätigen** hält fest, dass das Formular nach dem Pilot steht. Danach braucht jede neue Version einen Änderungsvermerk. Gab es noch keinen Pilot, fragt die App vorher nach; der Methodentext nennt den fehlenden Pilot dann als Einschränkung.
- **„Weiteres Formular“** bietet Gerüste für Bewertungsinstrumente (RoB 2, ROBINS-I, AMSTAR 2, ROBIS, JBI-Checklisten). Aus Lizenzgründen liefert die App nur Domänen und Stufen, nicht die Signalfragen; maßgeblich ist das Original.

## Eine Extraktionsstufe

![Die Seite einer Extraktionsstufe](images/formular-stufe.png)

Die Leitung öffnet eine Runde im Bereich „Ablauf“. Im Dialog steht der Umfang „Alle eingeschlossenen …“ oben, darunter für den Pilot „Erprobung: Stichprobe je Quellenart“. Fehlt der Station noch das Formular, sagt das der Dialog gleich und führt mit **„Formular anlegen“** zum Reiter. Der freie Ablauf hat keine Formular-Station; wer extrahieren will, legt ein Review mit einer anderen Vorlage an.

Die Tabelle zeigt je Quelle den Stand: offen, extrahiert, Konflikt, nachzutragen, fertig.

**Werte aus dem Pilot:** Gibt es zu Quellen abgeglichene Werte aus dem Extraktionspilot, bietet die Stufe „Werte übernehmen“ an. Sie werden zu deinen eigenen Werten, die du hier prüfst; fertig meldest du jede Quelle selbst.

## Extrahieren

![Die Eingabe neben dem Volltext](images/extraktion.png)

Links der Volltext, rechts das Formular.

- **Aus dem Volltext übernehmen:** Text im PDF auswählen. In der Leiste darüber übernimmt „In „Feld“ übernehmen“ ihn in das zuletzt gewählte Feld, „In Feld übernehmen …“ in ein anderes Textfeld des Formulars; „Kopieren“ legt ihn in die Zwischenablage. Übernommener Text wird zugleich markiert, und das Feld merkt sich die Stelle; „S. n ↗“ springt später dorthin zurück.
- **Speichern geht von selbst:** Jedes Feld wird gespeichert, sobald du es verlässt; die Seite zeigt „Gespeichert um …“ mit der Uhrzeit. Du kannst jederzeit aufhören, mit „Weiter“ zur nächsten Quelle gehen und später zurückkommen; nichts geht verloren.
- **„Fertig melden und weiter“** sagt nur, dass deine Eingabe für diese Quelle vollständig ist. Fehlende Pflichtfelder nennt die Seite darüber. Auch danach lässt sich noch ändern.
- **Fokus** (`F`) blendet alles außer Volltext und Formular aus.

## Abgleichen

Nach dem Entblinden zeigt die Stufe je Feld, wo die Eingaben auseinandergehen. Je Feld wird ein Konsenswert festgehalten. Bei „eine Person mit Prüfung“ extrahiert eine Person, eine zweite prüft und korrigiert.

Sind erst ein Teil der Quellen von genug Personen fertig gemeldet, fragt „Entblinden“ nach und nennt die Zahl.

**Wiederholbare Abschnitte** (etwa Befunde oder Primärstudien): Auch wer selbst extrahiert hat, klärt Abweichungen dort, unter den eigenen Einträgen im „Abgleich „Abschnitt““ mit den Knöpfen zum Festlegen. Haben zwei Personen vermutlich denselben Eintrag verschieden benannt, schlägt Lamella sie als Paar vor; „Als „…“ zusammenführen“ übernimmt die übereinstimmenden Werte und nennt die, die noch festzulegen sind.

Außer im Pilot lässt sich eine Stufe erst schließen, wenn keine Abweichung mehr offen ist. Wurde eine Runde doch zu früh geschlossen, bekommt eine weitere Runde der Station auch die Quellen, die sie nicht abgeglichen hat; der Methodentext nennt sie.

## Bewertung

Eine Bewertungsstation kann mehrere Formulare nebeneinander führen, eines je Studiendesign: Beim Öffnen einer Runde wählst du Formular und Quellenarten. Ein zweites Instrument für dieselben Quellen (etwa ROBIS neben AMSTAR 2) öffnest du als eigene Runde.

Der Bericht zeigt die Urteile unter **„Kritische Bewertung“** als Ampelgrafik und als „Bewertung je Domäne“. In der Ampel stehen Zeichen neben den Farben; „Nicht zutreffend“ hat ein eigenes (–).

## Ausgeben

Auf der Seite der Stufe (nicht, solange sie verblindet ist):

| Datei | Inhalt |
|---|---|
| Tabelle (CSV) | eine Zeile je Quelle |
| Langformat (CSV) | eine Zeile je Eintrag eines wiederholbaren Abschnitts, etwa je Arm oder Endpunkt |
| Häufigkeiten (CSV) | Auszählung der Auswahlfelder |
| JSON | Formular, Werte und Häufigkeiten |

Dezimalwerte bleiben Text und kommen zeichengleich an: „12,50“ bleibt „12,50“. Lamella rechnet keine Meta-Analyse.
