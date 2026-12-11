# Datenschutz

> **Kurz gesagt**
> - Lamella hat keinen Server und kein Konto. Deine Reviews bleiben auf deinem Computer.
> - Die Entwicklung erhält von der App nur etwas, wenn du einwilligst: ein **Lebenszeichen bei jedem Start** (siehe unten), verschlüsselt, ohne etwas über dich oder deine Reviews. Ohne Einwilligung bekommt sie nichts: keine Nutzungszahlen, keine Fehlerberichte.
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
| Lebenszeichen beim Start (nur mit Einwilligung, abschaltbar unter Einstellungen → „Über Lamella“) | eine Zufallsnummer der Installation, die Version der App, die Art des Systems; verschlüsselt | der Server der Entwicklung (`usage-lamella.dorianzwanzig.de`) |
| Zotero | Anfragen an Zotero auf deinem eigenen Rechner | niemand außerhalb |

Mit einer KI auf dem eigenen Rechner verlässt auch dabei nichts deinen Computer.

## Was ihr selbst weitergebt

- **Pakete und Rückmeldungen** enthalten Einträge, Entscheidungen und die Namen der Mitglieder.
- **Dateien im gemeinsamen Ordner** sind für je eine Person verschlüsselt. Wer den Ordner betreibt, sieht, dass und wann ausgetauscht wird.
- **Das Reproduktionspaket** enthält keine Namen und keine Abstracts, aber pseudonyme Kennungen.

## Seiten im Browser

„Fehler melden“, „Handbuch“, „Stern auf GitHub“ und „Einen Kaffee spendieren“ öffnen eine Seite im Browser oder einen Entwurf im Mailprogramm. Die App sendet dabei nichts. Ein Issue auf GitHub ist öffentlich.

## Lebenszeichen beim Start

Einmal fragt die App auf der Übersicht, ob sie bei jedem Start ein Lebenszeichen senden darf. Nichts ist vorgewählt; ein Nein ändert nichts an dem, was die App kann. Eine Entwicklungsversion sendet nie.

- **Was gesendet wird:** eine Zufallsnummer, die beim Einwilligen auf deinem Computer entsteht (nicht aus deinem Namen oder deinem Rechner abgeleitet), die Version der App und die Art des Systems, etwa „macos aarch64“. Nichts sonst. Genau diese Nachricht zeigt die App unter Einstellungen → „Über Lamella“.
- **Verschlüsselt:** Die App verschlüsselt die Nachricht für den Server der Entwicklung, bevor sie deinen Computer verlässt. Auf dem Weg läuft sie durch das Netz von Cloudflare, das den Inhalt nicht lesen kann, wohl aber wie bei jeder Anfrage deine Internetadresse und den Zeitpunkt sieht.
- **Gespeichert:** nur die Nachricht und der Tag, auf einem Server von Hetzner in Deutschland, 365 Tage lang; Sicherungskopien bis zu 14 Tage länger. Deine Internetadresse wird nicht gespeichert. Weil sich eine Installation an ihrer Nummer wiedererkennen lässt, sind die Angaben pseudonym, nicht anonym.
- **Abschalten:** Einstellungen → „Über Lamella“, Schalter „Lebenszeichen beim Start“. Die Nummer wird dann von deinem Computer gelöscht.
- **Löschen lassen:** Schreib die Nummer der Installation an die Adresse in der [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md); die Lebenszeichen werden sofort gelöscht und sind nach spätestens 14 Tagen auch aus den Sicherungskopien verschwunden.

## Geplant: freiwillige Nutzungsdaten

Noch nicht eingebaut; diese Version sendet nichts davon.

- **Nur, wenn du es einschaltest,** gesondert vom Lebenszeichen: welche Funktionen wie oft genutzt werden, wie lange Vorgänge dauern, welche Fehler auftreten. **Nie die Inhalte** deiner Reviews.
- **Ohne Bezug zu deiner Person** erhoben. Eine Zuordnung zu dir nehmen wir nur vor, wenn du es ausdrücklich wünschst, etwa damit wir einem gemeldeten Fehler nachgehen können.
- **Nur zur Verbesserung der App,** nicht an Dritte weitergegeben und nicht verkauft.

Bevor eine Version etwas davon sendet, steht in der [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md) genau, was gesendet wird, wohin, wie lange es gespeichert wird und wie du es abschaltest, und die App sagt es dir vorher.
