# Datenschutz

> **Kurz gesagt**
> - Lamella hat keinen Server. Die Entwicklung erhält von der App heute **keine Daten**: keine Nutzungszahlen, keine Fehlerberichte.
> - Von sich aus fragt die App nur nach Updates (abschaltbar). Jeder andere Abruf geschieht erst, wenn du die Funktion auslöst oder den Dienst eingerichtet hast.
> - Geplant ist eine Nutzungsstatistik und, freiwillig, das Teilen von Nutzungsdaten ohne Inhalte (siehe unten). Noch ist nichts davon eingebaut.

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
| Zotero | Anfragen an Zotero auf deinem eigenen Rechner | niemand außerhalb |

Mit einer KI auf dem eigenen Rechner verlässt auch dabei nichts deinen Computer.

## Was ihr selbst weitergebt

- **Pakete und Rückmeldungen** enthalten Einträge, Entscheidungen und die Namen der Mitglieder.
- **Dateien im gemeinsamen Ordner** sind für je eine Person verschlüsselt. Wer den Ordner betreibt, sieht, dass und wann ausgetauscht wird.
- **Das Reproduktionspaket** enthält keine Namen und keine Abstracts, aber pseudonyme Kennungen.

## Seiten im Browser

„Fehler melden“, „Handbuch“, „Stern auf GitHub“ und „Einen Kaffee spendieren“ öffnen eine Seite im Browser oder einen Entwurf im Mailprogramm. Die App sendet dabei nichts. Ein Issue auf GitHub ist öffentlich.

## Geplant: Nutzungsstatistik und freiwillige Nutzungsdaten

Noch nicht eingebaut; diese Version sendet nichts davon.

- **Nutzungsstatistik:** Um den Aufwand der Entwicklung begründen zu können, wollen wir erfahren, ob und wie viel Lamella genutzt wird. Keine Namen, keine E-Mail-Adressen, keine Inhalte.
- **Freiwillige Nutzungsdaten:** nur, wenn du es einschaltest: welche Funktionen wie oft genutzt werden, wie lange Vorgänge dauern, welche Fehler auftreten. **Nie die Inhalte** deiner Reviews.
- **Ohne Bezug zu deiner Person** erhoben. Eine Zuordnung zu dir nehmen wir nur vor, wenn du es ausdrücklich wünschst, etwa damit wir einem gemeldeten Fehler nachgehen können.
- **Nur zur Verbesserung der App,** nicht an Dritte weitergegeben und nicht verkauft.

Bevor eine Version etwas davon sendet, steht in der [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md) genau, was gesendet wird, wohin, wie lange es gespeichert wird und wie du es abschaltest, und die App sagt es dir vorher.
