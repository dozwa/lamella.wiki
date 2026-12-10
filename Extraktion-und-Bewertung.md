# Extraktion und Bewertung

> **Kurz gesagt**
> - Die Leitung baut ein **Formular**, das Team bestätigt es nach einem Pilot.
> - Jede Person füllt das Formular je Quelle aus, neben dem Volltext. Unterschiede werden nach dem Entblinden abgeglichen.
> - Bewertung (Verzerrungsrisiko) läuft genauso, mit einem Bewertungsformular.

## Quellen bündeln

Im Bereich **Quellen** fasst die Leitung mehrere Einträge zu einer Quelle zusammen (etwa Protokoll und Ergebnisartikel derselben Studie), wählt den Haupteintrag und setzt die Quellenart. Ein Bündel zählt im Bericht einmal.

## Das Formular

Im Bereich **Formular**:

- Feldtypen: Text, ganze Zahl, Dezimalzahl, Auswahl, Mehrfachauswahl, Zitat und „Befund“ (mit Belegzitat, Seite und Glaubwürdigkeit, für qualitative Reviews).
- Ein **wiederholbarer Abschnitt** nimmt mehrere Einträge je Quelle auf, etwa je Arm oder je Endpunkt. Das erste Feld ist die Bezeichnung des Eintrags.
- **Bestätigen** hält fest, dass das Formular nach dem Pilot steht. Danach braucht jede neue Version einen Änderungsvermerk.
- **„Weiteres Formular“** bietet Gerüste für Bewertungsinstrumente (RoB 2, ROBINS-I, AMSTAR 2, ROBIS, JBI-Checklisten). Aus Lizenzgründen liefert die App nur Domänen und Stufen, nicht die Signalfragen; maßgeblich ist das Original.

## Eine Extraktionsstufe

![Die Seite einer Extraktionsstufe](images/formular-stufe.png)

Die Tabelle zeigt je Quelle den Stand: offen, extrahiert, Konflikt, nachzutragen, fertig.

## Extrahieren

![Die Eingabe neben dem Volltext](images/extraktion.png)

Links der Volltext, rechts das Formular.

- **Aus dem Volltext übernehmen:** Text markieren und in das zuletzt gewählte Feld übernehmen. Das Feld merkt sich die Seite; „S. n ↗“ springt später dorthin zurück.
- **Speichern geht von selbst:** Jedes Feld wird gespeichert, sobald du es verlässt. Du kannst jederzeit aufhören, mit „Weiter“ zur nächsten Quelle gehen und später zurückkommen; nichts geht verloren.
- **„Fertig melden und weiter“** sagt nur, dass deine Eingabe für diese Quelle vollständig ist. Fehlende Pflichtfelder nennt die Seite darüber. Auch danach lässt sich noch ändern.
- **Fokus** (`F`) blendet alles außer Volltext und Formular aus.

## Abgleichen

Nach dem Entblinden zeigt die Stufe je Feld, wo die Eingaben auseinandergehen. Je Feld wird ein Konsenswert festgehalten. Bei „eine Person mit Prüfung“ extrahiert eine Person, eine zweite prüft und korrigiert.

Außer im Pilot lässt sich eine Stufe erst schließen, wenn keine Abweichung mehr offen ist.

## Bewertung

Eine Bewertungsstation kann mehrere Formulare nebeneinander führen, eines je Studiendesign: Beim Öffnen einer Runde wählst du Formular und Quellenarten. Der Bericht zeigt die Urteile als Ampelgrafik und als Verteilung je Domäne.

## Ausgeben

Auf der Seite der Stufe (nicht, solange sie verblindet ist):

| Datei | Inhalt |
|---|---|
| Tabelle (CSV) | eine Zeile je Quelle |
| Langformat (CSV) | eine Zeile je Eintrag eines wiederholbaren Abschnitts, etwa je Arm oder Endpunkt |
| Häufigkeiten (CSV) | Auszählung der Auswahlfelder |
| JSON | Formular, Werte und Häufigkeiten |

Dezimalwerte bleiben Text und kommen zeichengleich an: „12,50“ bleibt „12,50“. Lamella rechnet keine Meta-Analyse.
