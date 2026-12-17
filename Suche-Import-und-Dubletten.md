# Suche, Import und Dubletten

> **Kurz gesagt**
> - Lamella sucht nicht selbst in Datenbanken. Du hältst fest, **was wo gesucht wurde**, und liest die Treffer als Datei ein.
> - Jeder Import gehört zu einer Suchversion. Daraus entstehen später die Zahlen im Flussdiagramm und der Suchanhang.
> - Exakte Dubletten erkennt der Import, ähnliche schlägt die App vor: sichere auf einmal, die übrigen einzeln.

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
3. Datei wählen: **RIS**, **BibTeX** oder **PubMed (nbib)**, ab Version 0.6.1 auch **EndNote XML** (in EndNote: Datei → Exportieren, Dateityp XML). Dateien in UTF-16 oder Windows-1252, wie ältere EndNote- und Citavi-Exporte, werden mit richtigen Umlauten gelesen.

Ab Version 0.6.1 gibt es zwei weitere Wege:

- **Aus der Literaturverwaltung übernehmen:** Ist eine Bibliothek verknüpft (Zotero, EndNote, Citavi, JabRef oder ein Export, siehe [[Volltexte]]), übernimmt „Aus … übernehmen“ ihre Einträge mit Titel, Autoren, Jahr, Zeitschrift, Abstract, DOI und Schlagwörtern als Import, mit der gewählten Suche oder Quelle. Bei Zotero ist es die verknüpfte Bibliothek oder Sammlung, sonst immer die ganze Bibliothek.
- **Eintrag von Hand anlegen:** für einen einzelnen Fund ohne Datei, etwa aus der Handsuche. Nur der Titel ist Pflicht.

RIS- und BibTeX-Exporte nennen oft die PDF zu einem Eintrag. Lamella merkt sich diese Verweise beim Import auf deinem Rechner und schlägt die Dateien später im Bereich „Volltexte“ vor; ins Log und an das Team gehen die Pfade nicht.

Einträge mit gleicher DOI oder gleichem Titel und Jahr erkennt der Import als Dublette und screent sie nicht. Ab Version 0.6.0 gilt das nur, wenn nichts widerspricht: Ein anderer Titel bei gleicher DOI (Kongressbände geben oft allen Abstracts eines Supplements dieselbe DOI), Jahre mehr als eines auseinander oder eine andere erste Seite machen daraus ein Paar zum Prüfen.

## Mögliche Dubletten

Was nur ähnlich ist, erscheint darunter als Paar. Du entscheidest je Paar: Dublette (und welcher Eintrag bleibt) oder verschieden. In der JBI-Vorlage öffnet sich der Pilot erst, wenn kein Paar mehr offen ist.

Ab Version 0.6.0 vergleicht Lamella nach dem Vorbild von ASySD (Hair et al. 2023) mehrere Felder: Titel (Jaro-Winkler), Autoren, Jahr, DOI, PMID, Zeitschrift, Band, Heft, erste Seite und Abstract. Jedes Paar trägt eine Stufe:

- **sicher:** Titel und Autoren passen, ein weiteres Feld bestätigt (gleiche DOI oder PMID, zwei von Band, Heft und Seite, Abstract oder Zeitschrift), und nichts spricht dagegen.
- **prüfen:** ähnlich, aber nicht bestätigt, oder ein Feld spricht dagegen: verschiedene DOI, PMID, Band oder erste Seite, ein Erratum oder Kommentar auf nur einer Seite, verschiedene Jahre eines Cochrane-Reviews (meist Versionen).

Unter jedem Paar steht in einer Zeile, was jedes Feld sagt („Autoren 100 % · Band = · Abstract fehlt“); was dagegen spricht, ist rot.

- Der vorgeschlagene Eintrag, der bleiben soll, steht immer links; **„Vorschlag übernehmen“** ist der Hauptknopf.
- Nach einer Entscheidung sind die Knöpfe kurz gesperrt, damit ein zweiter Klick nicht schon das nächste Paar entscheidet.
- Die Paare zum Prüfen stehen so geordnet, dass oben steht, was die Felder am meisten stützen. Die Tasten **1**, **2** und **3** entscheiden das oberste Paar wie die drei Knöpfe (Vorschlag übernehmen, rechten behalten, keine Dublette).
- **„Alle … sicheren Paare bestätigen“** entscheidet die sicheren Paare auf einmal und zeigt vorher, welche es sind. Die Paare zum Prüfen bleiben dir.

### Regeln für Vorschläge und Expertenmodus

Die Leitung wählt über den Paaren, wie streng die App vorschlägt:

| Einstellung | Vorschlag ab Titelähnlichkeit | sicher ab | Autoren passen ab |
|---|---|---|---|
| Vorsichtig | 90 % | 97 % | 75 % |
| Standard (voreingestellt) | 85 % | 95 % | 75 % |
| Gründlich | 75 % | 95 % | 65 % |

Im **Expertenmodus** stellt die Leitung die Schwellen selbst ein, dazu den größten Abstand der Jahre (voreingestellt 1, weil „online vorab“ und „gedruckt“ oft ein Jahr auseinanderliegen) und welche Felder außer Titel, Jahr, DOI und PMID verglichen werden. Die Regeln gelten für das ganze Team, reisen mit dem Paket und stehen im Methodentext (PRISMA-S Punkt 16). Schon entschiedene Paare bleiben, wie sie sind. Die Grenzen einer Schwelle gelten, sobald du das Feld verlässt.

**Dubletten nach dem Screening:** Ist einer der beiden Einträge schon einer Stufe zugeteilt, schlägt die App vor, diesen zu behalten. Behält die Leitung trotzdem den anderen, gilt die Entscheidung zum entfernten Eintrag für den behaltenen: Ein Einschluss geht in die nächste Stufe, zum Volltext und in den Bericht mit.

Wie gut das trifft, steht unter [[Messungen|Messungen]]: Mit „Standard“ fand die App in fünf Testdatensätzen 93 % der Dubletten als exakt oder sicher, mit den geprüften Paaren 99,3 %; verloren gingen 15 von 114.033 Studien.

**Dubletten aus anderen Anwendungen:** Hast du schon vor dem Import in Zotero oder EndNote Dubletten entfernt, trägst du die Zahl hier ein. Die App hat diese Einträge nie gesehen; die Zahl erscheint im Flussdiagramm, und der Methodentext sagt, dass sie von der Leitung eingetragen wurde.

## Entscheidungen aus anderen Programmen übernehmen

Auf der Seite einer Stufe:

- **„Übernehmen“** liest deine eigenen Entscheidungen aus einer Datei von Rayyan oder Covidence ein, oder übernimmt sie aus einer früheren Runde dieses Reviews, etwa dem Pilot (siehe [[Screening|Screening]], Abschnitt „Pilot“). Sie werden zu gewöhnlichen, signierten Stimmen mit dem Vermerk, woher sie stammen. Ein Probelauf zeigt vorher, was zugeordnet werden konnte.
- **„KI-Screening“** (nur Leitung) vermerkt ein KI-Screening, das außerhalb der App lief. Es zählt nie als Stimme. Siehe [[KI einrichten und nutzen|KI-einrichten-und-nutzen]].

## Später nachsuchen

Ein Update braucht nichts Besonderes: neue Suchversion, neuer Import, weitere Runde. Eine weitere Runde einer Station bekommt die Einträge, die in keiner früheren Runde dieser Station waren, und die, die eine geschlossene Runde ohne Entscheidung gelassen hat. Im Dialog heißt dieser Umfang „Neue und unentschiedene Einträge“; der Methodentext nennt die übernommenen.

Bringt etwa die Zitationssuche neue Einträge, die noch in keiner Runde sind, zeigt die Station im Ablauf **„Folgerunde in „Titel/Abstract“ öffnen“** und führt direkt zum Dialog.
