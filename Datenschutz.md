# Datenschutz

> **Kurz gesagt**
> - Lamella hat keinen Server und kein Konto. Deine Reviews bleiben auf deinem Computer.
> - Beim ersten Start stimmst du den [Nutzungsbedingungen](https://github.com/dozwa/lamella/blob/main/docs/NUTZUNGSBEDINGUNGEN.md) zu; ändern sie sich oder die Datenschutzerklärung, fragt die App noch einmal. Das ist keine Einwilligung in Nutzungszahlen.
> - Die Entwicklung erhält von der App nur etwas, wenn du einwilligst, für jeden der **drei Teile der Nutzungszahlen** gesondert (siehe unten): ein Lebenszeichen beim Start, die Zahlen einer Sitzung, welche Funktionen benutzt werden. Alles verschlüsselt, nie etwas aus deinen Reviews. Ohne Einwilligung bekommt sie nichts.
> - Das **technische Protokoll** bleibt auf deinem Computer, bis du es selbst einer Fehlermeldung anhängst.
> - Von sich aus fragt die App sonst nur nach Updates (abschaltbar). Jeder andere Abruf geschieht erst, wenn du die Funktion auslöst oder den Dienst eingerichtet hast.

Die verbindliche Fassung ist die [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md) im Repository ([English](https://github.com/dozwa/lamella/blob/main/docs/PRIVACY.md)). Diese Seite fasst sie zusammen. Welche Dateien Lamella anlegt und was davon verschlüsselt ist, steht unter [[Dateien im Überblick|Dateien-im-Ueberblick]].

## Was wohin geht

| Funktion | Was gesendet wird | An wen |
|---|---|---|
| KI-Vorschlag im Screening | Titel und Fragestellung des Reviews, Kriterien, Begriffe, Titel und Abstract des Eintrags | der Dienst, den du eingetragen hast |
| KI-Vorschlag zur Extraktion | dazu die Felder des Formulars und der Text des Volltexts | derselbe Dienst |
| Relevanzsortierung „KI-Vorwissen“: „Bewerten lassen“ (nur Leitung) | wie beim KI-Vorschlag im Screening, für jeden Eintrag der Stufe | derselbe Dienst |
| Relevanzsortierung „semantisch“: „Berechnen“ | Titel und Abstract jedes Eintrags der Stufe, der Name des Modells | derselbe Dienst |
| Prüfung auf Rückzüge | die DOIs der geprüften Einträge | Crossref |
| Registrierung einlesen | die Kennung der Registrierung | OSF |
| Zeitstempel | ein Hashwert | der Dienst, den du eingetragen hast |
| Thesaurus laden | nichts außer der Anfrage nach der Datei | NLM (MeSH) oder FAO (AGROVOC) |
| Suche nach Updates (bei jedem Start, abschaltbar unter Einstellungen → „Über Lamella“) | nichts außer der Anfrage nach einer Datei; keine Version, keine Kennung | GitHub |
| Update installieren | nichts außer der Anfrage nach der Datei der neuen Version | GitHub |
| Lebenszeichen beim Start (nur mit Einwilligung, Einstellungen → „Über Lamella“ → „Nutzungszahlen“) | eine Zufallsnummer der Installation, die Version der App, die Art des Systems; verschlüsselt | der Server der Entwicklung (`usage-lamella.dorianzwanzig.de`) |
| Zahlen einer Sitzung, beim Schließen (gesonderte Einwilligung) | dazu: Minuten, Zahl der KI-Anfragen nach Art des Anbieters und Modell, Zahl der geöffneten Reviews und der Entscheidungen; verschlüsselt | derselbe Server |
| Benutzte Funktionen, beim Schließen (gesonderte Einwilligung) | dazu: wie oft jede Funktion benutzt wurde, unter festen Namen wie `tab:criteria`; verschlüsselt | derselbe Server |
| Zotero | Anfragen an Zotero auf deinem eigenen Rechner | niemand außerhalb |

Mit einer KI auf dem eigenen Rechner verlässt auch dabei nichts deinen Computer.

## Was ihr selbst weitergebt

- **Pakete und Rückmeldungen** enthalten Einträge, Entscheidungen und die Namen der Mitglieder.
- **Dateien im gemeinsamen Ordner** sind für je eine Person verschlüsselt. Wer den Ordner betreibt, sieht, dass und wann ausgetauscht wird.
- **Das Reproduktionspaket** enthält keine Namen und keine Abstracts, aber pseudonyme Kennungen.
- **Eine Fehlermeldung mit Protokoll** enthält, wenn du es ankreuzt, die letzten 30 Minuten des technischen Protokolls. Du siehst es vorher und schickst es selbst ab.

## Seiten im Browser

„Fehler melden“, „Handbuch“, „Stern auf GitHub“ und „Einen Kaffee spendieren“ öffnen eine Seite im Browser oder einen Entwurf im Mailprogramm. Die App sendet dabei nichts. Ein Issue auf GitHub ist öffentlich.

## Nutzungszahlen

Einmal fragt die App auf der Übersicht, ob sie Zahlen senden darf, zu jedem der drei Teile getrennt. Nichts ist vorab angekreuzt; ein Nein ändert nichts an dem, was die App kann. Wer schon nach dem Lebenszeichen allein gefragt wurde, wird einmal neu gefragt. Eine Entwicklungsversion sendet nie.

1. **Lebenszeichen beim Start:** eine Zufallsnummer, die beim ersten Einwilligen auf deinem Computer entsteht (nicht aus deinem Namen oder deinem Rechner abgeleitet), die Version der App und die Art des Systems, etwa „macos aarch64“.
2. **Zahlen einer Sitzung,** beim Schließen: wie lange die App offen war, wie viele KI-Anfragen an welche Art von Anbieter („openai“, „local“ …) und welches Modell gingen (nie die Adresse), wie viele Reviews geöffnet und wie viele Entscheidungen getroffen wurden, als Zahlen.
3. **Benutzte Funktionen,** beim Schließen: wie oft jede Funktion benutzt wurde, unter Namen aus einer festen Liste in der App (etwa `tab:criteria`, `look:focus`, `did:voteCast`). Nicht wann, nicht in welcher Reihenfolge, nicht in welchem Review.

- **Nie gesendet:** Namen, E-Mail-Adressen, Titel, Abstracts, Kriterien, Notizen, einzelne Entscheidungen, Volltexte, Dateinamen, Pfade, Kennungen von Reviews, API-Schlüssel.
- **Ansehen:** Genau die Nachrichten, wie sie gesendet würden, zeigt die App unter Einstellungen → „Über Lamella“ → „Nutzungszahlen“.
- **Verschlüsselt:** Die App verschlüsselt jede Nachricht für den Server der Entwicklung, bevor sie deinen Computer verlässt. Auf dem Weg läuft sie durch das Netz von Cloudflare, das den Inhalt nicht lesen kann, wohl aber wie bei jeder Anfrage deine Internetadresse und den Zeitpunkt sieht.
- **Gespeichert:** nur die Nachricht und der Tag, auf einem Server von Hetzner in Deutschland, 365 Tage lang; Sicherungskopien bis zu 14 Tage länger. Deine Internetadresse wird nicht gespeichert. Weil sich eine Installation an ihrer Nummer wiedererkennen lässt, sind die Angaben pseudonym, nicht anonym.
- **Ändern:** Einstellungen → „Über Lamella“ → „Nutzungszahlen“ → „Ändern …“, für jeden Teil einzeln. Nimmst du alle drei zurück, wird die Nummer von deinem Computer gelöscht.
- **Löschen lassen:** Schreib die Nummer der Installation an die Adresse in der [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md); die Angaben werden sofort gelöscht und sind nach spätestens 14 Tagen auch aus den Sicherungskopien verschwunden.

## Technisches Protokoll

Damit sich ein Fehler finden lässt, notiert Lamella in der Datei `diagnostics.log` im Datenordner, welche Befehle und Seiten benutzt wurden, wie lange sie dauerten und welche Fehlermeldung kam. Pfade, Dateinamen, Adressen, alles in Anführungszeichen und alles, was wie ein Schlüssel aussieht, nimmt die App heraus, bevor sie schreibt; Titel, Abstracts, Entscheidungen und Namen kommen nicht hinein.

- **Es bleibt auf deinem Computer.** In „Fehler melden“ kannst du die letzten 30 Minuten ansehen und anhängen oder als Datei speichern und selbst an eine E-Mail hängen.
- **Abschalten und löschen:** Einstellungen → „Über Lamella“ → „Technisches Protokoll führen“ und „Protokoll löschen“.
