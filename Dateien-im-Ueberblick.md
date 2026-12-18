# Dateien im Überblick

> **Kurz gesagt**
> - Lamella speichert alles in einem Ordner auf deinem Computer. Jedes Review ist eine eigene Datei. Diese Dateien sind **nicht verschlüsselt**; geschützt sind sie nur durch deinen Mac (Anmeldung, FileVault).
> - Verschlüsselt sind dein privater Schlüssel (im Schlüsselbund des Macs, in der Anmeldeinformationsverwaltung von Windows bzw. im Schlüsselbund des Systems unter Linux), deine Sicherung (`.ortkey`) und alles, was ihr austauscht (`.ortpkg`, `.ortvotes`, Dateien im gemeinsamen Ordner).
> - Signiert ist jede Entscheidung im Log. Die Signatur zeigt, wer etwas entschieden hat und dass niemand es nachträglich geändert hat. Sie verbirgt nichts.
> - Lamella führt ein technisches Protokoll ohne Inhalte, Namen und Pfade (`diagnostics.log`, abschaltbar). Nutzungszahlen sendet es nur mit deiner Einwilligung, für jeden der drei Teile gesondert (siehe [[Datenschutz|Datenschutz]]).

Diese Seite listet jede Art von Datei, die Lamella anlegt oder liest: wozu sie dient, wie sie aufgebaut ist, was darin steht und was davon verschlüsselt ist. Was über das Netz geht, steht auf der Seite [[Datenschutz|Datenschutz]].

## Der Datenordner

Auf dem Mac: `~/Library/Application Support/org.openreviewtool.desktop/`. Unter Windows: `%APPDATA%\org.openreviewtool.desktop\`. Unter Linux: `~/.local/share/org.openreviewtool.desktop/`. Die Entwicklungsfassung „Lamella Dev“ hat einen eigenen Ordner (`…desktop.dev`) und einen eigenen Eintrag im Schlüsselbund bzw. in der Anmeldeinformationsverwaltung.

| Datei | Wozu | Aufbau | Was darin steht | Schutz |
|---|---|---|---|---|
| `identity.json` | deine Identität | JSON: ID, Name, öffentlicher Schlüssel | dein Name, deine ID (eine zufällige Kennung) | lesbar |
| privater Schlüssel | signiert deine Entscheidungen | Ed25519-Schlüssel | dein geheimer Schlüssel | im **Schlüsselbund** des Macs, in der **Anmeldeinformationsverwaltung** von Windows bzw. im **Secret Service** unter Linux (Dienst `open-review-tool`, bei Lamella Dev `open-review-tool-dev`), nie als Datei |
| Schlüssel der KI | Zugang zu deinem KI-Dienst | Text | der API-Schlüssel | im **Schlüsselbund** bzw. in der **Anmeldeinformationsverwaltung** (Konto `ai-api-key`), nie in den Einstellungen |
| `settings.json` | Einstellungen der App | JSON | Sprache, Darstellung, Tastenkürzel, Adresse, Modell und Prompts der KI, Ordner für Exporte und Pakete, Adresse des Zeitstempeldienstes | lesbar |
| `key-access`, `support.json`, `update.json`, `terms.json` | Merkzettel der App: ob der Hinweis zum Schlüsselbund kam, wann die Frage nach Unterstützung kommt, welche Version schon angekündigt wurde, welcher Fassung der Bedingungen du wann zugestimmt hast | Text bzw. JSON | nichts Persönliches | lesbar |
| `usage.json` | deine Einwilligungen zu den drei Teilen der Nutzungszahlen | JSON | deine Antworten, solange du eingewilligt hast die Zufallsnummer der Installation, und Zahlen, die noch auf das Senden warten | lesbar |
| `diagnostics.log` | technisches Protokoll, um Fehler zu finden (abschaltbar, wird ab 400 kB auf die neuere Hälfte gekürzt) | Text, eine Zeile je Ereignis mit Zeit | Namen von Befehlen und Seiten, Dauer, Fehlermeldungen ohne Pfade, Dateinamen, Adressen, Zitate, Schlüssel und Namen | lesbar |
| `reviews/<ID>.ortreview` | **ein Review** (mit `-wal` und `-shm`, solange es offen ist) | SQLite-Datenbank, siehe unten | Einträge mit Abstracts, alle Entscheidungen und Notizen, Namen der Mitglieder | **nicht verschlüsselt**; jedes Ereignis signiert |
| `embeddings.sqlite` | Vektoren für die semantische Relevanzsortierung | SQLite: Modell, Prüfsumme von Titel und Abstract, Vektor | kein Text, aber die Vektoren lassen ungefähr auf den Inhalt schließen | lesbar |
| `thesauri/<Name>.sqlite` | geladene Standard-Thesauri (MeSH, AGROVOC, GEMET) | SQLite: Begriffe, Bezeichnungen, Definitionen, Ober- und Unterbegriffe | öffentliche Vokabulare; dazu der Name der Datei, falls du sie selbst gewählt hast | lesbar |
| `beispiele/` | PDFs der Beispiel-Reviews | PDF | nur Erfundenes | lesbar |
| `uebungen/<ID>/` | Übungsdateien eines Lernmoduls: Trefferdateien, Suchstring, PDFs, beim Modul zu zweit die Identitätsdatei und die Rückmeldungen des Übungspartners | RIS, Text, PDF, `.ortid`, `.ortvotes` | nur Erfundenes | lesbar; die Rückmeldungen wie jede `.ortvotes` nur für dich |
| `uebungen/.partner-<ID>/` | der Übungspartner des Lernmoduls zu zweit: sein Schlüssel und seine Kopie des Übungsreviews | JSON, SQLite | ein erfundener Name, sein **privater Schlüssel unverschlüsselt**, die erfundenen Einträge | lesbar; der Schlüssel gilt nur für dieses Übungsreview und wird mit ihm gelöscht |
| `erhalten/<ID>/`, `bibliothek/<ID>/` (ab 0.6.1) | Volltexte, die die Leitung als Datei geschickt hat; ein entpacktes Citavi-Archiv | PDF; Citavi-Projekt mit Anhängen | was in den PDFs und im Projekt steht | lesbar |

Außerdem legt die Oberfläche Daten im Speicher des Systems ab (Mac: `~/Library/WebKit/org.openreviewtool.desktop/`, Windows: `%LOCALAPPDATA%\org.openreviewtool.desktop\`, Linux: im Speicher von WebKitGTK unter dem Namen der App): nur die erkannte Tastaturbelegung.

**Gelöschte Reviews** kommen in den Papierkorb, lesbar wie zuvor, bis du ihn leerst.

### Was in einer Review-Datei steht

Eine `.ortreview` ist eine SQLite-Datenbank. Jedes Programm, das SQLite lesen kann, kann sie öffnen.

| Tabelle | Inhalt | Geht an andere? |
|---|---|---|
| `event` | Das **Log**: jede Entscheidung als Ereignis mit Typ, Zeitpunkt (sekundengenau), Person (nur als ID), Inhalt, Hash des vorigen Ereignisses und Signatur. Kann nicht geändert oder gelöscht werden. Darin stehen Stimmen, Gründe, Notizen, Konsense, Kriterien, Suchen, Formulare und Werte, markierte Stellen aus Volltexten (wörtlich), die Namen importierter Dateien und die Pfade der Volltexte relativ zum Ordner. **Keine Namen.** | ja, in Paketen und im Reproduktionspaket |
| `person` | Die **Namen** der Mitglieder zu ihren IDs. Die einzige Stelle mit Namen; sie lässt sich löschen, ohne dass das Log bricht. | in Paketen, nicht im Reproduktionspaket |
| `record` | Die Einträge: Titel, **Abstract**, Autorinnen und Autoren, Jahr, Zeitschrift, DOI, PMID, Schlagwörter und alle Felder der Importdatei | in Paketen; im Reproduktionspaket ohne Abstract und ohne die übrigen Felder |
| `import_batch` | Welche Datei wann von wem importiert wurde, mit Prüfsumme | ja |
| `stage_assignment` | Welche Einträge in welcher Stufe sind | ja |
| `meta` | **Nur auf diesem Computer:** Einstellungen des Reviews (Farbe, Prompts, Archiv), Ordner der Volltexte und der gemeinsame Ordner (als Pfad), Gedächtnis des Abgleichs über den gemeinsamen Ordner, Dauer von KI-Anfragen, bei einem Übungsreview das Lernmodul und sein Stand | nie |

Die Ereignisse sind so verkettet: Der Hash ist SHA-256 über das Ereignis in einer festen JSON-Form (RFC 8785), die Signatur Ed25519 über diesen Hash. Jede Person hat je Review eigene Ketten, eine für Leitung und Klärung und eine je Stufe für ihre Stimmen.

## Dateien zum Austausch

| Datei | Wozu | Aufbau | Lesbar | Verschlüsselt |
|---|---|---|---|---|
| `.ortid` | Identitätsdatei, schickst du der Leitung | JSON | Name, ID, öffentlicher Schlüssel | nichts; nicht geheim |
| `.ortkey` | Sicherung deiner Identität, für einen neuen Rechner | JSON | Name, ID, öffentlicher Schlüssel | der **private Schlüssel**: XSalsa20-Poly1305, Schlüssel aus deinem Passwort mit Argon2id (64 MiB, 3 Durchgänge). Passwort mindestens 10 Zeichen, nirgends gespeichert. Reviews sind nicht enthalten. |
| `.ortpkg` | Paket der Leitung an ein Mitglied | Umschlag (JSON) mit verschlüsseltem Inhalt | nur die IDs von Review, Absender und Empfänger und die Art der Datei | der **ganze Inhalt**: gepackt (gzip) und als *sealed box* nur für die empfangende Person verschlüsselt (X25519, XSalsa20-Poly1305) |
| `.ortvotes` | Rückmeldung eines Mitglieds an die Leitung | wie `.ortpkg` | wie `.ortpkg` | wie `.ortpkg`, nur für die Leitung |
| `…ortx` im gemeinsamen Ordner | dasselbe automatisch über einen geteilten Ordner | wie `.ortpkg`; Name `<Review>.<von>.<an>.<pkg/votes>.ortx` | IDs im Namen und im Umschlag; wer den Ordner betreibt, sieht, wann sich etwas ändert | wie `.ortpkg` |
| `.ortfiles` (ab 0.6.1) | Volltexte von der Leitung an Mitglieder | eine lesbare Kopfzeile (JSON), dann jede PDF einzeln verschlüsselt | IDs von Review, Absender und Empfängern, Zahl der Dateien | nur die genannten Empfänger |

**Was in einem Paket steckt** (entschlüsselt): Titel des Reviews, die Namen aller Mitglieder, alle Einträge mit Abstracts, die Zuordnung zu Stufen und das Log. Solange eine Stufe verblindet ist, fehlen darin die Stimmen der anderen.

**Was in einer Rückmeldung steckt:** nur deine eigenen Ereignisse und dein Name, keine Einträge.

Die Verschlüsselung sagt nicht, wer eine Datei geschrieben hat; das belegen die Signaturen der Ereignisse darin. Pakete aus Versionen vor dem gemeinsamen Ordner waren unverschlüsselt; Lamella liest sie noch.

Führen mehrere Personen ein Review gemeinsam, bekommt jede Leitung eine eigene Rückmeldung; ihr **Name steht dann im Dateinamen**.

## Reproduktionspaket

Ein Ordner `reproduktionspaket-<Datum>/` für ein Repositorium wie Zenodo oder OSF. Nichts darin ist verschlüsselt; es ist zum Veröffentlichen gedacht.

| Datei | Inhalt |
|---|---|
| `reproduktionspaket.ortpub` | Das ganze Log, signiert, dazu die Einträge **ohne Abstract** und ohne die übrigen Felder der Importdatei, **keine Namen**. Mit einer Bestätigung der Leitung, die den Stand festhält. |
| `metadata.json`, `README.md` | Titel, Beschreibung, Lizenz, Registrierung, Zahl der Einträge und Ereignisse und der Fingerabdruck des Schlüssels jedes Mitglieds |
| Berichtsdateien | Flussdiagramm, Methodentext, Suchanhang, Tabellen, Checkliste, Glossar und Weiteres, je nachdem, was das Review enthält. Die RIS-Datei der Eingeschlossenen ist hier ohne Abstracts. |

**Pseudonym heißt nicht anonym.** Das Paket nennt Personen nur über IDs, enthält aber Zeitpunkte, Notizen, wörtliche Stellen aus Volltexten und die Namen der Importdateien. Wer das Team kennt, kann Stimmen zuordnen. Lies vor dem Veröffentlichen die Notizen durch. Prüfen lässt sich das Paket mit `ort-verify`, siehe [[Nachweis|Nachweis]].

## Exporte

Alles, was du exportierst, landet lesbar und unsigniert dort, wo du es speicherst.

| Export | Inhalt, auf den du achten solltest |
|---|---|
| Stufe als CSV oder JSON | Entscheidungen je Person; in der CSV sind die **Namen der Mitglieder Spaltenköpfe**, die JSON enthält Notizen. Während eine Stufe verblindet ist, gibt es keinen Export. |
| Formular (Extraktion, Bewertung) als CSV oder JSON | die Werte je Quelle |
| Berichtsdateien | wie im Reproduktionspaket, die RIS-Datei aber **mit Abstracts**; die Liste der Rückzüge mit Notizen |
| Registrierung als Markdown | deine Texte zur Registrierung |
| Zeitstempel `.tst` | das Token des Dienstes: ein Hash und dessen Zertifikat, nichts vom Inhalt |

„Fehler melden“ öffnet nur einen Entwurf im Mailprogramm oder eine Seite auf GitHub; die App speichert und sendet dabei nichts.

## Dateien, die Lamella nur liest

| Datei | Was davon bleibt |
|---|---|
| Treffer der Suche (RIS, BibTeX, PubMed) | alle Felder in der Tabelle `record`; Name und Prüfsumme der Datei im Log |
| Entscheidungen aus einem anderen Programm (CSV) | deine Stimmen, mit dem Namen der Datei |
| KI-Screening von außerhalb (CSV) | Ergebnis, Modell und Prompt-Angabe im Log |
| Volltexte (PDF) im verknüpften Ordner, in Zotero oder (ab 0.6.1) in einer für das Team verknüpften Bibliothek von EndNote, Citavi oder JabRef | nur Pfad im Ordner, Zotero-Schlüssel oder Pfad innerhalb der Bibliothek, dazu Prüfsumme und Größe. Die PDFs werden nie verändert; kopiert werden sie nur auf deinen Wunsch in den Volltext-Ordner. |
| Bibliothek einer Literaturverwaltung (`.enl`, `.ctv6`, `.ctv6archive`, `.bib`) oder ein Export, ab 0.6.1 | auf deinem Rechner: wo sie liegt und welche Datei zu welchem Eintrag gehört (Tabelle `meta`). Verknüpft die Leitung, zusätzlich im Log: Programm und Dateiname. Ein Citavi-Archiv wird in den Datenordner entpackt (`bibliothek/`), bis du die Verknüpfung löst. |
| Thesaurus-Dateien (MeSH, AGROVOC, GEMET) | der Index im Datenordner |
| `.ortid`, `.ortkey`, `.ortpkg`, `.ortvotes` | siehe oben |

## Was nie dein Gerät verlässt

Einstellungen, Ordnerpfade, Schlüssel der KI, Vektoren, Thesaurus-Indizes, das Gedächtnis des gemeinsamen Ordners und die Archiv-Markierung kommen nie ins Log und nie in ein Paket.

## Worauf du achten solltest

- **Schütze deinen Rechner.** Review-Dateien und gelöschte Reviews im Papierkorb sind lesbar, mit Abstracts, Namen und allen Entscheidungen. FileVault verschlüsselt die ganze Platte.
- **Exporte und Berichte sind lesbar.** Gib eine CSV mit Stimmen nur weiter, wenn die Namen darin hingehören.
- **Verschicke Pakete ruhig per Mail oder Cloud.** Sie sind verschlüsselt; sichtbar sind dort nur IDs.
- **Lies Notizen und markierte Stellen**, bevor du ein Reproduktionspaket veröffentlichst.
- **Bewahre die Sicherung `.ortkey` getrennt vom Passwort auf.** Mit beiden kann jemand in deinem Namen signieren.
