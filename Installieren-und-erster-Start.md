# Installieren und erster Start

> **Kurz gesagt**
> - Lamella läuft auf dem Mac (Apple Silicon, macOS 11 oder neuer).
> - Beim ersten Start legst du deine **Identität** an: einen Namen und einen Schlüssel, mit dem die App deine Entscheidungen signiert.
> - Sichere die Identität gleich. Ohne sie kannst du in deinen Reviews nicht weiterarbeiten.

## Installieren

1. Lade das Disk-Image von der [Releases-Seite](https://github.com/dozwa/lamella/releases) und ziehe die App in den Ordner „Programme“.
2. Die App ist noch nicht signiert. macOS blockiert sie deshalb beim ersten Öffnen. Gib sie frei unter **Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“**.

Die Version 0.3.0 heißt auf der Releases-Seite und im Finder noch „Open Review Tool“. Das ist dieselbe App unter ihrem früheren Namen; deine Daten bleiben beim Wechsel auf eine neuere Version erhalten.

## Die Identität anlegen

Beim ersten Start fragt die App nach deinem Namen. Sie erzeugt dazu ein Schlüsselpaar:

- Der **private Schlüssel** liegt im Schlüsselbund deines Macs unter „open-review-tool“. macOS fragt beim Zugriff unter Umständen nach deinem Passwort.
- Der **öffentliche Schlüssel** und dein Name stehen in deiner **Identitätsdatei** (`.ortid`). Diese Datei gibst du der Leitung eines Reviews, damit sie dich aufnehmen kann.

In einem Review steht im Log nur eine pseudonyme Kennung. Dein Name liegt getrennt davon und fehlt in allem, was veröffentlicht wird.

## Die Identität sichern

**Einstellungen → Identität → „Identität sichern“** schreibt eine Datei (`.ortkey`), die deinen Schlüssel mit einem Passwort verschlüsselt enthält. Bewahre Datei und Passwort getrennt auf. Die App speichert das Passwort nirgends; ohne es ist die Sicherung wertlos.

Auf einem neuen Mac wählst du beim ersten Start „Ich habe schon eine Identität“ und stellst sie aus der Sicherung wieder her.

> **Eine Identität, ein Computer.** Arbeite nicht auf zwei Macs gleichzeitig unter derselben Identität. Die Ketten deiner Entscheidungen gabeln sich sonst, und beim Zusammenführen wird ein Teil abgelehnt.

## Erst einmal ausprobieren

Auf der Übersicht legt **„Beispiele anlegen …“** fertige Beispiel-Reviews an: eines frisch eingerichtet, eines mitten im Screening, eines bei den Volltexten, eines mit fertigem Bericht und eines zum gemeinsamen Ausprobieren. Die Einträge sind erfunden. Ein Beispiel lässt sich wie jedes Review wieder löschen (im Review unter „Einstellungen“).

## Wo die Daten liegen

| Was | Wo |
|---|---|
| Reviews (eine Datei je Review) | `~/Library/Application Support/org.openreviewtool.desktop/reviews/` |
| Einstellungen | `settings.json` im selben Ordner |
| privater Schlüssel, API-Schlüssel der KI | Schlüsselbund von macOS |

Für eine Sicherung genügt eine Kopie dieses Ordners, dazu die Sicherung der Identität. Lege den Ordner nicht in eine Cloud: Ein Sync-Dienst kann die Dateien beschädigen. Weitergegeben werden Pakete, nie die Review-Dateien selbst.

## Sprache und Aussehen

Unter **Einstellungen** (auch ⌘,) wählst du Sprache (Deutsch, Englisch), helles oder dunkles Erscheinungsbild, Schriftgröße, Dichte und die Tastenkürzel. Ein Review kann einzelne Werte überschreiben; das steht dort unter „Einstellungen“.
