# Suche, Import und Dubletten

> **Kurz gesagt**
> - Lamella sucht nicht selbst in Datenbanken. Du hältst fest, **was wo gesucht wurde**, und liest die Treffer als Datei ein.
> - Jeder Import gehört zu einer Suchversion. Daraus entstehen später die Zahlen im Flussdiagramm und der Suchanhang.
> - Exakte Dubletten erkennt der Import, ähnliche entscheidest du einzeln.

## Die Suche festhalten

![Der Bereich Suche mit Suchversionen](images/suche.png)

Im Bereich **Suche** legst du je Quelle (MEDLINE, Scopus, Handsuche …) eine Suche an: Suchstring, Datum, Grenzen und die gemeldete Trefferzahl. Auf Wunsch Zeile für Zeile mit den Treffern je Zeile.

- Eine geänderte Suche ist eine **neue Version** mit einem Änderungsvermerk. Die alte bleibt sichtbar.
- **„Peer-Review vermerken“** hält fest, wer die Suche geprüft hat (etwa nach PRESS).
- Ein Begriff aus dem Begriffsverzeichnis lässt sich mit seinen Synonymen als ODER-Block in eine Suchzeile einfügen.

## Treffer einlesen

![Der Bereich Import](images/import.png)

Im Bereich **Import**:

1. Suche und Version wählen, zu der die Datei gehört. Eine gerade angelegte Suche ist schon vorgewählt.
2. Herkunft wählen (Datenbank, Register, Zitationssuche, andere Quelle).
3. Datei wählen: **RIS**, **BibTeX** oder **PubMed (nbib)**.

Einträge mit gleicher DOI oder gleichem Titel und Jahr erkennt der Import als Dublette und screent sie nicht.

## Mögliche Dubletten

Was nur ähnlich ist, erscheint darunter als Paar. Du entscheidest je Paar: Dublette (und welcher Eintrag bleibt) oder verschieden. In der JBI-Vorlage öffnet sich der Pilot erst, wenn kein Paar mehr offen ist.

- Der vorgeschlagene Eintrag, der bleiben soll, steht immer links; **„Vorschlag übernehmen“** ist der Hauptknopf.
- Nach einer Entscheidung sind die Knöpfe kurz gesperrt, damit ein zweiter Klick nicht schon das nächste Paar entscheidet.
- **„Alle … mit gleichem Titel bestätigen“** entscheidet alle Paare mit gleichem Titel auf einmal und zeigt vorher, welche es sind.

**Dubletten aus anderen Anwendungen:** Hast du schon vor dem Import in Zotero oder EndNote Dubletten entfernt, trägst du die Zahl hier ein. Die App hat diese Einträge nie gesehen; die Zahl erscheint im Flussdiagramm, und der Methodentext sagt, dass sie von der Leitung eingetragen wurde.

## Entscheidungen aus anderen Programmen übernehmen

Auf der Seite einer Stufe:

- **„Übernehmen“** liest deine eigenen Entscheidungen aus einer Datei von Rayyan oder Covidence ein, oder übernimmt sie aus einer früheren Runde dieses Reviews, etwa dem Pilot (siehe [[Screening|Screening]], Abschnitt „Pilot“). Sie werden zu gewöhnlichen, signierten Stimmen mit dem Vermerk, woher sie stammen. Ein Probelauf zeigt vorher, was zugeordnet werden konnte.
- **„KI-Screening“** (nur Leitung) vermerkt ein KI-Screening, das außerhalb der App lief. Es zählt nie als Stimme. Siehe [[KI einrichten und nutzen|KI-einrichten-und-nutzen]].

## Später nachsuchen

Ein Update braucht nichts Besonderes: neue Suchversion, neuer Import, weitere Runde. Eine weitere Runde einer Station bekommt die Einträge, die in keiner früheren Runde dieser Station waren, und die, die eine geschlossene Runde ohne Entscheidung gelassen hat. Im Dialog heißt dieser Umfang „Neue und unentschiedene Einträge“; der Methodentext nennt die übernommenen.

Bringt etwa die Zitationssuche neue Einträge, die noch in keiner Runde sind, zeigt die Station im Ablauf **„Folgerunde in „Titel/Abstract“ öffnen“** und führt direkt zum Dialog.
