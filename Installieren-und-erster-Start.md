# Installieren und erster Start

> **Kurz gesagt**
> - Lamella läuft auf dem Mac mit Apple Silicon (M1 und neuer), macOS 11 oder neuer.
> - Beim ersten Start legst du deine **Identität** an: einen Namen und einen Schlüssel, mit dem die App deine Entscheidungen signiert.
> - Sichere die Identität gleich. Ohne sie kannst du in deinen Reviews nicht weiterarbeiten.

## Installieren

Lade das Disk-Image von der [Releases-Seite](https://github.com/dozwa/lamella/releases) und ziehe die App in den Ordner „Programme“. Seit Version 0.4.0 ist die App signiert und notarisiert; macOS öffnet sie ohne Umweg.

**Intel-Macs:** Ab Version 0.5.0 gibt es Lamella nur noch für Apple Silicon, weil sich Intel-Macs im Projekt nicht testen lassen. Auf einem Intel-Mac bleibst du bei Version 0.4.1.

Die Version 0.3.0 heißt auf der Releases-Seite und im Finder noch „Open Review Tool“. Das ist dieselbe App unter ihrem früheren Namen; deine Daten bleiben beim Wechsel auf eine neuere Version erhalten.

## Updates

Lamella sieht beim Start nach, ob es eine neuere Version gibt, zeigt, was sich geändert hat, und installiert sie auf Wunsch mit **„Installieren und neu starten“**. Die Suche ist nur ein Abruf einer Datei bei GitHub; abschalten lässt sie sich unter **Einstellungen → „Über Lamella“** („Beim Start nach Updates suchen“), dort sucht auch **„Jetzt suchen“** von Hand.

## Die Identität anlegen

Beim ersten Start fragt die App nach deinem Namen und erklärt in einem Satz, wozu der Schlüssel dient; Genaueres steht hinter „Mehr“. Sie erzeugt dazu ein Schlüsselpaar:

- Der **private Schlüssel** liegt im Schlüsselbund deines Macs unter „open-review-tool“. Nach einem Update fragt macOS unter Umständen einmal nach deinem Passwort; mit „Immer erlauben“ fragt es nicht wieder.
- Der **öffentliche Schlüssel** und dein Name stehen in deiner **Identitätsdatei** (`.ortid`). Diese Datei gibst du der Leitung eines Reviews, damit sie dich aufnehmen kann.

In einem Review steht im Log nur eine pseudonyme Kennung. Dein Name liegt getrennt davon und fehlt in allem, was veröffentlicht wird.

## Die Identität sichern

**Einstellungen → Identität → „Identität sichern“** schreibt eine Datei (`.ortkey`), die deinen Schlüssel mit einem Passwort verschlüsselt enthält. Bewahre Datei und Passwort getrennt auf. Die App speichert das Passwort nirgends; ohne es ist die Sicherung wertlos.

Auf einem neuen Mac wählst du beim ersten Start „Ich habe schon eine Identität“ und stellst sie aus der Sicherung wieder her.

> **Eine Identität, ein Computer.** Arbeite nicht auf zwei Macs gleichzeitig unter derselben Identität. Die Ketten deiner Entscheidungen gabeln sich sonst, und beim Zusammenführen wird ein Teil abgelehnt.

## Erst einmal ausprobieren

Auf der Startseite steht der Bereich **„Zum Kennenlernen“**: „Beispiele anlegen …“, „Rundgang im Handbuch“ (öffnet [[Erste Schritte|Erste-Schritte]]) und die Tasten fürs Screening. Solange du noch kein eigenes Review hast, steht er ganz oben.

**„Beispiele anlegen …“** legt fertige Beispiel-Reviews in verschiedenen Ständen an: frisch eingerichtet, mitten im Screening, im Pilot, bei den Volltexten, mit fertigem Bericht und eines zum gemeinsamen Ausprobieren. Einträge und Teammitglieder sind erfunden. Ein Beispiel lässt sich wie jedes Review wieder löschen (im Review unter „Einstellungen“).

Welches Beispiel wofür taugt und was du darin ausprobieren kannst, zeigt der Rundgang [[Erste Schritte|Erste-Schritte]].

Unter **„Deine Reviews“** zeigt jedes Review seinen Stand: wie viele Stationen erledigt sind und was als Nächstes ansteht.

## Wo die Daten liegen

| Was | Wo |
|---|---|
| Reviews (eine Datei je Review) | `~/Library/Application Support/org.openreviewtool.desktop/reviews/` |
| Einstellungen | `settings.json` im selben Ordner |
| privater Schlüssel, API-Schlüssel der KI | Schlüsselbund von macOS |

Für eine Sicherung genügt eine Kopie dieses Ordners, dazu die Sicherung der Identität. Lege den Ordner nicht in eine Cloud: Ein Sync-Dienst kann die Dateien beschädigen. Weitergegeben werden Pakete, nie die Review-Dateien selbst.

## Sprache und Aussehen

Unter **Einstellungen** (auch ⌘,) wählst du Sprache (Deutsch, Englisch), helles oder dunkles Erscheinungsbild, Schriftgröße, Dichte und die Tastenkürzel. Ein Review kann einzelne Werte überschreiben; das steht dort unter „Einstellungen“.
