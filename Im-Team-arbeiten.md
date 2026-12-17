# Im Team arbeiten

> **Kurz gesagt**
> - Es gibt keinen Server. Jede Person hat eine eigene Kopie des Reviews; der Stand reist als Datei.
> - Die Leitung verteilt **Pakete**, die Mitglieder schicken **Rückmeldungen** zurück.
> - Mit einem **gemeinsamen Ordner** geschieht beides von selbst.
> - Verblindung hängt nicht an der Oberfläche: Was eine Person nicht sehen darf, steht nicht in ihrer Datei.

## Mitglieder aufnehmen

![Der Bereich Mitglieder](images/mitglieder.png)

1. Jede Person speichert ihre **Identitätsdatei** (`.ortid`): auf der Übersicht oder in den Einstellungen.
2. Sie schickt die Datei der Leitung.
3. Die Leitung wählt im Bereich **Mitglieder** die Datei und eine Rolle.

Neben jedem Mitglied steht der Fingerabdruck seines Schlüssels. Vergleicht ihn einmal auf einem anderen Weg (am Telefon, im Gespräch), dann ist sicher, dass die Datei von der richtigen Person stammt.

## Als Mitglied: der kurze Weg

Du wurdest in ein Review eingeladen und willst nur mitarbeiten? Mehr als diese Schritte brauchst du nicht:

1. **App installieren und Identität anlegen** ([[Installieren und erster Start|Installieren-und-erster-Start]]).
2. **Identitätsdatei schicken:** auf der Startseite oder unter Einstellungen speichern und der Leitung schicken (Mail, Chat). Sie enthält deinen Namen und deinen öffentlichen Schlüssel, nichts Geheimes.
3. **Paket einlesen:** Die Leitung schickt dir ein Paket (`.ortpkg`) oder sagt dir, welchen gemeinsamen Ordner du verknüpfen sollst. Mit **„Paket einlesen“** entsteht daraus das Review auf deinem Mac.
4. **Arbeiten:** Im Review führt **„Als Nächstes“** im Bereich **Ablauf** zu deiner offenen Arbeit. Wie das Screening geht, steht unter [[Screening|Screening]].
5. **Zurückschicken:** Speichere im Bereich **Austausch** eine **Rückmeldung** und schick sie der Leitung. Mit einem gemeinsamen Ordner reicht **„Abgleichen“**, oft geschieht das von selbst.
6. **Wiederholen:** Öffnet die Leitung eine neue Runde oder entblindet sie, bekommst du ein neues Paket. Lies es ein wie beim ersten Mal.

Zum Üben, bevor es ernst wird: [[Erste Schritte|Erste-Schritte]].

## Von Hand austauschen

![Der Bereich Austausch](images/austausch.png)

| Datei | Wer erstellt sie | Inhalt |
|---|---|---|
| Paket (`.ortpkg`) | die Leitung, je Mitglied | der Stand des Reviews für diese Person |
| Rückmeldung (`.ortvotes`) | jedes Mitglied | die eigenen signierten Entscheidungen |

Der Kreislauf:

1. Die Leitung speichert für jedes Mitglied ein Paket und schickt es (Mail, Chat, Stick).
2. Das Mitglied liest es mit **„Paket einlesen“** ein. Beim ersten Mal entsteht daraus das Review.
3. Das Mitglied arbeitet und speichert eine **Rückmeldung**.
4. Die Leitung liest die Rückmeldungen ein, entblindet, klärt, schließt und verteilt neue Pakete.

Dieselbe Datei zweimal einzulesen ändert nichts.

## Gemeinsamer Ordner

Statt Dateien von Hand zu verschicken, verknüpft jedes Mitglied im Bereich **Austausch** denselben Ordner eines Sync-Dienstes oder Laufwerks (Nextcloud, Seafile, Laufwerk der Hochschule).

- **„Abgleichen“** liest ein, was für dich neu im Ordner liegt, und legt deinen Stand dort ab. Von selbst geschieht das beim Öffnen des Reviews, beim Öffnen der Screening-Seite (vor dem Abstimmen) und nach jedem Schritt der Leitung, den das Team wissen muss: Runde öffnen, entblinden, schließen, neue Regeln, neues Formular.
- Ohne verknüpften Ordner erinnert die App die Leitung nach solchen Schritten: „Schick den Mitgliedern unter „Austausch“ ein neues Paket.“
- Jede Datei (`.ortx`) ist für genau eine Person verschlüsselt. Der Ordner darf dem ganzen Team gehören, ohne dass die Verblindung leidet.
- Ein neues Mitglied liest einmal seine `.ortx`-Datei aus dem Ordner ein und ist damit im Review und mit dem Ordner verknüpft.
- Eine halb synchronisierte Datei meldet die App als „noch nicht lesbar“ und versucht es beim nächsten Abgleich wieder.

> **Die Review-Datei selbst gehört nicht in den Ordner.** In den Ordner kommen nur die Austauschdateien, die die App dort ablegt.

## Verblindung

Solange eine Stufe verblindet ist, enthält ein Paket nur die eigenen Stimmen der Person, die es bekommt. Die Leitung sieht, wie viele Stimmen jede Person abgegeben hat, aber nicht, wer zu welchem Eintrag wie gestimmt hat. Erst **„Entblinden“** macht die Stimmen sichtbar; danach lassen sich Konflikte klären. Aus einer verblindeten Stufe lässt sich keine Folgestufe öffnen, weil deren Einträge die Einschlüsse verrieten.

## Wenn etwas abgelehnt wird

Beim Einlesen prüft die App jede Entscheidung: Signatur, lückenlose Kette, Rechte der Person, Regeln der Stufe. Was nicht passt, wird einzeln abgelehnt und mit Grund genannt, etwa eine Stimme in einer schon geschlossenen Stufe. Eine Datei mit falscher Signatur oder von einer unbekannten Person wird ganz abgelehnt.

Abgelehnt wird auch eine Rollenvergabe von jemandem, der zu diesem Zeitpunkt nicht Leitung oder Admin war, und ein Ereignis, dessen Zeitstempel mehr als 24 Stunden in der Zukunft oder vor dem vorigen Ereignis derselben Person liegt, etwa weil eine Uhr falsch geht. Ein solches Ereignis wird nicht gespeichert; die Datei lässt sich später erneut einlesen. Ältere Versionen als 0.6.3 prüfen das noch nicht, deshalb sollten alle im Team aktualisieren.

Kommt deine Stimme oder ein Formularwert erst bei der Leitung an, nachdem sie die Stufe geschlossen hat, erfährst du es mit dem nächsten Paket: „In „…“ kam deine Arbeit an … erst nach dem Schließen der Stufe an und zählt nicht.“ Solche Hinweise und Abweisungen bleiben im Bereich **Austausch** stehen, bis jemand **„Gesehen“** wählt, und erscheinen danach nicht bei jedem Abgleich neu.

Ist eine Datei für jemand anderen bestimmt, sagt die Meldung, für wen, und wie deine eigene Datei im Ordner heißt.
