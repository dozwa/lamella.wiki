# Ein Review einrichten

> **Kurz gesagt**
> - „Review anlegen …“ fragt nur nach Titel und Review-Typ. Danach führt der **Einrichtungsassistent** durch alles Weitere.
> - Jeder Schritt speichert sofort. Der Assistent lässt sich wieder öffnen, bis die erste Stufe geöffnet ist.
> - Regeln einer Stufe stehen fest, sobald sie geöffnet ist. Überlege sie vorher.

![Der Einrichtungsassistent](images/einrichten.png)

## Review-Typen

Der Typ legt fest, welche Stationen das Review hat und wie streng die Regeln sind. Wähle nach deiner Frage:

| Deine Frage | Typ | Was das heißt |
|---|---|---|
| Was gibt es zu einem Thema, und wo fehlt Forschung? | **JBI Scoping Review** | Ein Überblick über ein Forschungsfeld. Ihr wählt zu zweit aus, tragt zusammen, was die Quellen untersuchen, und bewertet ihre Qualität nicht. |
| Wirkt etwas, und wie stark ist der Beleg? | **Systematic Review** | Eine eng gefasste Frage, streng beantwortet: alles doppelt und verblindet, dazu eine Bewertung, wie verlässlich jede Studie ist. |
| Was sagen die vorhandenen Reviews zusammen? | **Umbrella Review (JBI)** | Eure Quellen sind selbst Reviews. Die App zeigt, wo sie dieselben Studien zählen. |
| Wie erleben Menschen etwas? | **Qualitative Evidenzsynthese (JBI)** | Ihr sammelt Befunde aus Interviews und anderen qualitativen Studien, jeweils mit Zitat als Beleg, und fasst sie zusammen. |
| Ich brauche schnell eine belastbare Antwort. | **Rapid Review** | Erst üben zwei Personen gemeinsam, bis sie sich einig sind; danach entscheidet eine, und eine zweite prüft die Ausschlüsse. |
| Wo steht das Feld gerade? | **State of the Art** | Eine Person genügt, nichts wird blockiert. Gut für die Einleitung einer Arbeit oder die Lehre. |
| Ich will erst einmal ausprobieren. | **Frei** | Keine Vorgaben, nur Screening, keine Formulare. |

Für Fachleute, nach welcher Leitlinie sich jeder Typ richtet:

| Vorlage | Richtet sich nach |
|---|---|
| JBI Scoping Review | JBI Manual, Bericht nach PRISMA-ScR |
| Systematic Review | Cochrane Handbook ohne Meta-Analyse, Bewertung des Verzerrungsrisikos, PRISMA 2020 |
| Umbrella Review (JBI) | JBI Manual, Überschneidung der Primärstudien (CCA), Checkliste PRIOR |
| Qualitative Evidenzsynthese (JBI) | JBI Manual, Frage nach PICo, Meta-Aggregation, Checkliste ENTREQ |
| Rapid Review | Cochrane Rapid Reviews (2024): doppelter Pilot bis Kappa 0,8, danach eine Person mit Prüfung |
| State of the Art | eine Stimme, keine Prüfungen |
| Frei | keine Vorgaben, nichts wird blockiert |

Beim Anlegen sagt jeder Typ in Alltagssprache, wann er passt. Weißt du es nicht, schlägt **„Welcher Typ passt?“** ihn über eine Frage vor („Was willst du herausfinden?“).

## Die Schritte des Assistenten

1. **Ablauf.** Die Stationen der Vorlage, zuerst als Übersicht. **„Passt so (empfohlen)“** übernimmt sie; mit **„Anpassen …“** kannst du Stationen weglassen, umbenennen und ihre Prüfungen (Gates) anpassen. Eine Station mit Gate sperrt alle späteren, bis die Prüfung besteht. Der Assistent bietet nur Prüfungen an, deren Werkzeug die Vorlage hat.
2. **Regeln.** Je Station: Auswahlregel (einstimmig, liberal, eine Person mit Prüfung), Stimmen je Eintrag, Verblindung, Konfliktregel (Diskussion, dritte Person), ob „Maybe“ erlaubt ist, ob ein Ausschlussgrund Pflicht ist. Was die Station selbst festlegt (etwa den Hauptgrund beim Volltext), steht als „von der Station festgelegt“ da und ist nicht änderbar. Prüfmenge und KI-Zweitstimme erscheinen nur, wo die Auswahlregel sie nutzt („Eine Stimme, zweite Person prüft“). Stimmst du allein ab, sind die Regeln eingeklappt („Regeln zeigen“).
3. **Team.** Mitglieder über ihre Identitätsdateien aufnehmen und Rollen vergeben. Siehe [[Im Team arbeiten|Im-Team-arbeiten]].
4. **Kriterien.** Ein- und Ausschlusskriterien mit Kürzel (I1, E1 …), nach dem Schema der Vorlage (etwa Population, Concept, Context). Die Kürzel der Ausschlusskriterien sind später die Ausschlussgründe. Ein neues Kriterium steht hinter dem letzten seiner Art. Gehst du mit ungespeicherten Kriterien auf „Weiter“, fragt der Assistent nach.
5. **Teilmengen** (optional). Eine Stufe in Teile aufteilen und Personen zuweisen.
6. **Literaturverwaltung** (optional, ab Version 0.6.1). Wähle das Programm, mit dem ihr die Literatur verwaltet (Zotero, EndNote, Citavi, JabRef, ein anderes oder keines), verknüpfe die Bibliothek und lege den Ordner für Volltexte fest. Die PDFs kommen meist erst nach dem Screening von Titel und Abstract dazu; ist die Bibliothek verknüpft, findet Lamella sie dann ohne neuen Export. „Einträge übernehmen“ holt Titel, Abstract und die übrigen Angaben aller Einträge gleich ins Review. Siehe [[Volltexte]].
7. **Suche und Import.** Siehe [[Suche, Import und Dubletten|Suche-Import-und-Dubletten]]. Sind die Treffer eingelesen, führt **„Erste Stufe öffnen“** direkt zur ersten Stufe.
8. **Formulare.** Extraktionsformular und Bewertungsinstrumente. Siehe [[Extraktion und Bewertung|Extraktion-und-Bewertung]].
9. **Übersicht.** Zeigt, was noch fehlt.

## Allein arbeiten

Du kannst ein Review auch ohne Team führen: Du bist dann Leitung und die einzige Person, die abstimmt.

- **Typ:** „State of the Art“ ist dafür gemacht. Die anderen Typen sind für zwei Stimmen je Eintrag gedacht; ihre Prüfungen, etwa die Übereinstimmung im Pilot, setzen ein Team voraus.
- **Was wegfällt:** Konflikte, Klärung, Verblindung und Übereinstimmung. Die Seite einer Stufe blendet sie aus, die Regeln im Assistenten sind eingeklappt („Regeln zeigen“).
- **Was bleibt:** Alles andere, vom Import bis zum Bericht. Der Methodentext nennt als Einschränkung, dass nur eine Person ausgewählt hat.
- **Später ein Team:** Nimmst du später Mitglieder auf, greifen die Regeln, sobald sie abstimmen.

## Kriterien und Schlagwörter

![Der Kriterieneditor](images/kriterien.png)

Zu den Kriterien gehören Schlagwörter, die die App im Titel und Abstract hervorhebt: grün für Einschluss, rot für Ausschluss. Eine neue Fassung der Kriterien ist eine neue Version. Eine Stufe zeigt und prüft immer die Version, mit der sie geöffnet wurde.

## Begriffe

![Das Begriffsverzeichnis](images/begriffe.png)

Der Bereich **Begriffe** ist Thesaurus und Glossar des Reviews. Nennt ein Schlagwort einen Begriff, werden auch dessen Synonyme und Unterbegriffe hervorgehoben. „Aus Thesaurus“ übernimmt Begriffe aus MeSH, AGROVOC oder einer eigenen SKOS-Datei; die App lädt den Thesaurus dafür einmal auf deinen Mac.

## Der Bereich „Ablauf“

![Der Ablauf eines Reviews mit seinen Stationen](images/ablauf.png)

Nach dem Einrichten ist „Ablauf“ die Startseite des Reviews. Jede Station zeigt ihren Zustand (gesperrt, offen, läuft, abgeschlossen) und ihre Prüfungen. Hier öffnest du Stufen und weitere Runden.

Oben steht **„Als Nächstes: …“**. Ein Klick führt zur offenen Runde („Weiter screenen“, „Weiterarbeiten“) oder zur Station, die als Nächstes dran ist.

- **Regeln später ändern:** Die Tabelle der Regeln steht unten auf dieser Seite. Eine Änderung veröffentlicht eine neue Fassung des Ablaufs mit einem Vermerk und erscheint im Bericht als Abweichung, wenn das Protokoll schon registriert ist. Hat die Leitung Schwelle oder Regel einer Station geändert, sagt der Text der Station, was jetzt gilt.
- **Ein Gate übersteuern:** Mit **„Übersteuern …“** (rechts an der Station) kann die Leitung eine nicht bestandene Prüfung mit Begründung übergehen. Auch das steht im Bericht.

## Umbenennen und löschen

Im Review unter **Einstellungen**: Der Titel gilt für alle, sobald sie das nächste Paket eingelesen haben. Löschen legt die Datei in den Papierkorb des Macs; von dort lässt sie sich zurücklegen. Gelöscht wird nur deine Kopie.

## Archivieren

Ab Version 0.5.1. Ein Review, das du nicht mehr täglich brauchst, etwa ein abgeschlossenes, legst du ins Archiv: im Review unter **Einstellungen** → **Archiv** → **„Archivieren“**. Es verschwindet dann aus der Liste der Reviews in der Seitenleiste und auf der Startseite.

- **Wo es dann steht:** Am Ende der Liste der Reviews steht **„Archiv“** mit der Zahl der archivierten Reviews. Die Seite zeigt jedes mit seinem Stand und deiner Rolle.
- **Weiter benutzen:** Ein Klick auf den Titel öffnet das Review wie gewohnt; du kannst darin weiterarbeiten, Pakete einlesen und Berichte speichern. Oben steht dann ein Hinweis, dass es im Archiv liegt.
- **Wieder aktivieren:** Auf der Seite „Archiv“, im Hinweis oben im Review oder unter **Einstellungen** → **Archiv** mit **„Wieder aktivieren“**. Das Review steht dann wieder in der Liste.
- **Löschen:** Auf der Seite „Archiv“ mit **„Löschen …“**, genau wie unter „Umbenennen und löschen“ beschrieben.

Archivieren ändert nichts am Review selbst: Es kommt nichts ins Log und nichts in ein Paket. Das Archiv gilt nur für deinen Rechner; bei den anderen Mitgliedern bleibt das Review, wo es ist.
