# Datenschutz

> **Kurz gesagt**
> - Lamella hat keinen Server. Die Entwicklung erhält von der App **keine Daten**: keine Nutzungszahlen, keine Fehlerberichte.
> - Die App fragt von sich aus bei keinem Dienst an. Jeder Abruf geschieht erst, wenn du die Funktion auslöst oder den Dienst eingerichtet hast.

Die verbindliche Fassung ist die [Datenschutzerklärung](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md) im Repository ([English](https://github.com/dozwa/lamella/blob/main/docs/PRIVACY.md)). Diese Seite fasst sie zusammen.

## Was wohin geht

| Funktion | Was gesendet wird | An wen |
|---|---|---|
| KI-Vorschlag im Screening | Titel und Fragestellung des Reviews, Kriterien, Begriffe, Titel und Abstract des Eintrags | der Dienst, den du eingetragen hast |
| KI-Vorschlag zur Extraktion | dazu die Felder des Formulars und der Text des Volltexts | derselbe Dienst |
| Prüfung auf Rückzüge | die DOIs der geprüften Einträge | Crossref |
| Registrierung einlesen | die Kennung der Registrierung | OSF |
| Zeitstempel | ein Hashwert | der Dienst, den du eingetragen hast |
| Thesaurus laden | nichts außer der Anfrage nach der Datei | NLM (MeSH) oder FAO (AGROVOC) |
| Zotero | Anfragen an Zotero auf deinem eigenen Mac | niemand außerhalb |

Mit einer KI auf dem eigenen Mac verlässt auch dabei nichts deinen Computer.

## Was ihr selbst weitergebt

- **Pakete und Rückmeldungen** enthalten Einträge, Entscheidungen und die Namen der Mitglieder.
- **Dateien im gemeinsamen Ordner** sind für je eine Person verschlüsselt. Wer den Ordner betreibt, sieht, dass und wann ausgetauscht wird.
- **Das Reproduktionspaket** enthält keine Namen und keine Abstracts, aber pseudonyme Kennungen.

## Seiten im Browser

„Fehler melden“, „Handbuch“, „Stern auf GitHub“ und „Einen Kaffee spendieren“ öffnen eine Seite im Browser oder einen Entwurf im Mailprogramm. Die App sendet dabei nichts. Ein Issue auf GitHub ist öffentlich.
