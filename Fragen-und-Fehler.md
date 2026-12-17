# Fragen und Fehler

## Häufige Fragen

**Windows warnt: „Der Computer wurde durch Windows geschützt“.**
Der Installer ist nicht von Microsoft signiert. Wähle „Weitere Informationen“, dann „Trotzdem ausführen“. Er kommt von der Releases-Seite des Projekts; Updates prüft die App danach selbst mit ihrer eingebauten Signatur.

**macOS sagt, die App könne nicht geöffnet werden.**
Seit Version 0.4.0 ist die App signiert und notarisiert. Bei einer älteren Version gibst du sie frei unter Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“.

**Läuft Lamella auf meinem Intel-Mac?**
Bis Version 0.4.1. Neuere Versionen gibt es nur für Apple Silicon (M1 und neuer).

**macOS fragt nach meinem Passwort.**
Die App liest deinen Schlüssel aus dem Schlüsselbund. Mit „Immer erlauben“ fragt macOS nicht wieder.

**Eine Station ist gesperrt.**
Eine frühere Station hat ihre Prüfung noch nicht bestanden. Unter „Ablauf“ steht an der gesperrten Station, worauf sie wartet.

**Ich sehe die Stimmen der anderen nicht.**
Die Stufe ist verblindet. Die Leitung entblindet sie, wenn alle fertig sind; danach brauchst du ein neues Paket oder einen Abgleich.

**Meine Stimmen kommen bei der Leitung nicht an.**
Du musst eine Rückmeldung speichern und schicken, oder im gemeinsamen Ordner abgleichen. Die Leitung muss sie einlesen.

**Meine Arbeit „zählt nicht“.**
Deine Stimmen oder Formularwerte kamen bei der Leitung erst an, nachdem sie die Stufe geschlossen hatte. Das erfährst du mit dem nächsten Paket im Bereich „Austausch“.

**Beim Einlesen wurden Ereignisse abgelehnt.**
Der Bericht nach dem Einlesen nennt je Ereignis den Grund. Häufig: Die Stufe war schon geschlossen, oder ein früheres Ereignis derselben Person fehlt. Im zweiten Fall hilft eine neue, vollständige Rückmeldung. Liegt ein Zeitstempel mehr als 24 Stunden in der Zukunft, geht eine Uhr falsch; die Datei lässt sich später erneut einlesen.

**Kann ich auf zwei Rechnern arbeiten?**
Nicht gleichzeitig unter derselben Identität. Für einen Umzug: Identität sichern, auf dem neuen Rechner wiederherstellen, den Datenordner kopieren, den alten nicht weiter benutzen. Das geht auch von einem Mac auf einen Windows-Rechner und zurück.

**Kann ich eine Entscheidung löschen?**
Nein. Du kannst sie durch eine neue ersetzen, solange die Stufe offen ist. Die frühere bleibt im Log.

**Gibt es Lamella für Windows oder Linux?**
Für Windows ab Version 0.5.2 (64 Bit, Installer auf der Releases-Seite), für Linux ab Version 0.6.0 (x64, als AppImage und als Paket für Debian und Ubuntu). Das Prüfwerkzeug gibt es für alle drei Systeme. Im Team kann jede Person ihr eigenes System benutzen; die Austauschdateien sind dieselben.

**Rechnet Lamella eine Meta-Analyse?**
Nein. Die extrahierten Werte gibst du als CSV aus und rechnest in R oder einem anderen Programm weiter.

## Grenzen

- Die App ist eine frühe Version.
- Sie sucht nicht selbst in Datenbanken.
- Sie schreibt nichts nach Zotero.
- Updates sucht und installiert die App selbst (siehe [[Installieren und erster Start|Installieren-und-erster-Start]]); einen Intel-Mac unterstützt sie nur bis Version 0.4.1.

## Einen Fehler melden

**„Fehler melden“** in der Seitenleiste stellt ein paar Fragen und öffnet dann einen Entwurf im Mailprogramm oder ein ausgefülltes Issue auf GitHub. Abgeschickt wird erst dort, von dir. Die Meldung enthält, was du schreibst, die Version von App und macOS und die Seite, auf der du warst, ohne Kennungen von Reviews.

Füge keine Review-Dateien an ein öffentliches Issue an: Sie enthalten Namen und Entscheidungen.

Direkt: [Issues auf GitHub](https://github.com/dozwa/lamella/issues)
