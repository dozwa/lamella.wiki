# Volltexte

> **Kurz gesagt**
> - Volltexte bleiben, wo sie sind: in einem **Ordner** auf deinem Rechner oder in deiner **Literaturverwaltung**. Die App liest sie und ändert sie nie.
> - Ab Version 0.6.1 liest Lamella neben Zotero auch EndNote, Citavi und JabRef direkt und bei jedem anderen Programm einen Export. **Erprobt ist bisher nur Zotero;** EndNote, Citavi und JabRef sind als experimentell gekennzeichnet.
> - Jeder Eintrag bekommt einen Status: beschafft, nicht beschaffbar oder offen.
> - Das Volltext-Screening öffnet sich erst, wenn kein Eintrag mehr offen ist. Die Leitung kann es mit Begründung früher freigeben.
> - Liegen die PDFs in einer Zotero-Gruppe, braucht jedes Mitglied die Gruppe in seinem eigenen Zotero. Ohne gemeinsame Bibliothek verteilt die Leitung die Volltexte als Datei.

![Der Bereich Volltexte](images/volltexte.png)

## Wer einen Volltext braucht

Alle Einträge, die nach Titel und Abstract eingeschlossen wurden. Die Zahlen oben zeigen, wie viele beschafft, nicht beschaffbar und offen sind.

## Aus einem Ordner

1. **„Ordner wählen“** verknüpft einen Ordner mit PDFs. Wo er liegt, gilt nur für diesen Rechner und steht nicht im Log; jedes Mitglied verknüpft seinen eigenen. Fehlt der Ordner auf deinem Mac, zeigt auch der PDF-Leser im Screening, in der Extraktion und im Bereich „Volltexte“ den Knopf „Ordner wählen“.
2. **„Im Ordner suchen“** schlägt zu jedem Eintrag passende Dateien vor (nach DOI, Autor, Jahr, Titel im Dateinamen). Du bestätigst jede Zuordnung.
3. Die App merkt sich die Prüfsumme der Datei. **„Dateien prüfen“** zeigt, ob eine Datei fehlt oder sich geändert hat.

## Aus der Literaturverwaltung (ab Version 0.6.1)

Die Gruppe **„Literaturverwaltung“** gilt für jedes Programm. **„Verknüpfen …“** öffnet einen Dialog: Programm wählen, die Hinweise lesen, verknüpfen. **„Dateien suchen“** liest danach alles Verknüpfte neu und schlägt zu den offenen Einträgen die Dateien vor; du bestätigst jede Zuordnung. Kommen später PDFs dazu, suchst du einfach noch einmal. Am besten verknüpfst du die Literaturverwaltung schon in der Einrichtung, im Schritt „Literaturverwaltung“ (siehe [[Ein Review einrichten|Ein-Review-einrichten]]).

| Programm | Was du wählst | Zu beachten |
|---|---|---|
| **Zotero** | Bibliothek oder Sammlung, über Zoteros lokale Schnittstelle | Zotero muss laufen. Verknüpfen kann nur die Leitung. |
| **EndNote** (experimentell) | die Bibliothek `.enl` (auf dem Mac auch `.enlp`); der Ordner `.Data` muss daneben liegen | Ab EndNote X9.3. **EndNote schließen,** solange Lamella liest. Ältere Bibliotheken und `.enlx`: in EndNote als XML exportieren und über „Anderes Programm“ wählen. |
| **Citavi** 6 und 7 (experimentell) | das Projekt `.ctv6`; die Anhänge liegen daneben in „Citavi Attachments“ | Auf Mac und Linux und für Cloud-Projekte: in Citavi über Datei → Dieses Projekt → „Archivkopie erstellen“ ein Archiv `.ctv6archive` erzeugen und das wählen. Ein Archiv ist ein Stand von einem Tag; nach neuen PDFs erzeugst du ein neues. |
| **JabRef** (experimentell) | die Bibliothek `.bib` | Lamella sucht die Dateien in den Ordnern, die JabRef in der Bibliothek festhält, und neben der Datei. |
| **Anderes Programm** | einen Export als RIS, BibTeX oder EndNote XML, mit Anhängen oder Dateipfaden | Mendeley, Paperpile, Papers und RefWorks nennen im Export keine brauchbaren Pfade: Lege die PDFs in den Ordner und nutze „Im Ordner suchen“. |

„Experimentell“ heißt: Das direkte Lesen ist an nachgebauten Dateien und wenigen offenen Beispielen geprüft, noch nicht an echten Bibliotheken mit PDFs. Prüfe die Vorschläge, bevor du sie bestätigst, und melde über „Fehler melden“, was nicht stimmt.

**Wo die PDF danach liegt,** hängt davon ab, wer verknüpft hat:

- **Die Leitung verknüpft EndNote, Citavi oder JabRef:** Die Bibliothek gilt dann für das Team, wie eine Zotero-Bibliothek. Die PDFs bleiben in der Bibliothek. Im Log stehen das Programm, der Dateiname der Bibliothek, je Volltext der Pfad innerhalb der Bibliothek und die Prüfsumme, aber kein Pfad deines Rechners. Jedes Mitglied verknüpft seine eigene Kopie derselben Bibliothek und liest die Volltexte direkt daraus; eine andere Datei unter demselben Namen fällt an der Prüfsumme auf.
- **Sonst** (ein Mitglied verknüpft für sich, oder es ist ein Export): Liegt die Datei im verknüpften Ordner, wird sie dort zugeordnet. Liegt sie woanders, kopiert **„In den Volltext-Ordner kopieren und zuordnen“** sie hinein, als „Autor - Jahr - Titel.pdf“. Das Original bleibt unberührt.

Wer noch Version 0.6.0 nutzt, kann ein Review mit einer so für das Team verknüpften Bibliothek erst nach dem Update einlesen.

Aus der verknüpften Literaturverwaltung lassen sich auch die **Einträge** selbst übernehmen, siehe [[Suche, Import und Dubletten|Suche-Import-und-Dubletten]].

### Zotero

„Verknüpfen …“ (bis Version 0.6.0 „Bibliothek wählen“ in einer eigenen Gruppe „Zotero“) liest über die lokale Schnittstelle von Zotero (ab Version 7; in den Zotero-Einstellungen unter „Erweitert“ einschalten). Die App ordnet Einträge und ihre PDF-Anhänge zu. Sie schreibt nichts nach Zotero.

Welche Bibliothek verknüpft ist und welcher Anhang zu welchem Eintrag gehört, steht im Log und kommt mit jedem Paket zu den anderen. Die PDFs selbst gehen nicht mit.

### Im Team: Volltexte aus einer Zotero-Gruppe

Liegen die PDFs in einer **Gruppenbibliothek** von Zotero, liest Lamella bei jedem Mitglied aus dessen eigenem Zotero. Die Gruppe selbst verwaltet ihr in Zotero, nicht in Lamella. Die Zotero-Hilfe erklärt das im Detail: [Gruppen](https://www.zotero.org/support/groups), [Synchronisierung](https://www.zotero.org/support/sync), [Speicherplatz](https://www.zotero.org/support/storage).

#### Für die Leitung

1. **Gruppe anlegen:** in Zotero über Datei → Neue Bibliothek → „Neue Gruppe …“ oder auf zotero.org über [„Create a New Group“](https://www.zotero.org/groups/new). Für ein Review passt eine **private** Gruppe: Nur Mitglieder sehen sie.
2. **Rechte festlegen** in den [Einstellungen der Gruppe](https://www.zotero.org/support/groups#library_settings): Wer die Bibliothek lesen und bearbeiten darf und wer Dateien bearbeiten darf. Für das Screening reicht Lesen; wer beim Beschaffen hilft, braucht Schreibrechte.
3. **Mitglieder einladen** über „Members Settings“ der Gruppe. Jedes Mitglied braucht ein eigenes Zotero-Konto.
4. **Speicherplatz einplanen:** Die PDFs einer Gruppe zählen zum Speicher der Person, der die Gruppe gehört. Kostenlos sind 300 MB; für viele Volltexte braucht es meist ein [größeres Speicherpaket](https://www.zotero.org/storage). WebDAV synchronisiert keine Gruppenbibliotheken.
5. **PDFs ablegen,** am besten in einer eigenen Sammlung für das Review (etwa „Volltext-Screening“), jeweils als Anhang am passenden Eintrag.
6. **In Lamella verknüpfen:** Unter „Volltexte“ mit „Bibliothek wählen“ die Gruppe und die Sammlung wählen, die Vorschläge prüfen und bestätigen. Verknüpfung und Zuordnung kommen mit dem nächsten Paket zu den Mitgliedern.

Kommen später PDFs dazu (Fernleihe), legst du sie in derselben Sammlung ab, ordnest sie in Lamella zu und schickst ein neues Paket. Ersetzt du ein schon zugeordnetes PDF, ordne es neu zu: Lamella erkennt die geänderte Datei an der Prüfsumme.

#### Für Mitglieder

Einmal einrichten:

1. **Zotero** installieren (Version 7 oder neuer, also auch die aktuelle) und mit deinem Zotero-Konto anmelden (Einstellungen → Synchronisierung).
2. **Der Gruppe beitreten:** Die Leitung lädt dich auf zotero.org in die Gruppe ein; nimm die Einladung an. Nach dem nächsten Synchronisieren erscheint die Gruppe links in Zotero.
3. **Dateien laden lassen:** Unter Einstellungen → Synchronisierung → Dateisynchronisierung für Gruppen „Dateien herunterladen: **beim Synchronisieren**“ wählen. Bei „nach Bedarf“ liegt ein PDF erst auf deinem Mac, wenn du es in Zotero einmal geöffnet hast; Lamella meldet sonst „Zotero hat für diesen Anhang keine lokale Datei.“
4. **Schnittstelle einschalten:** Einstellungen → Erweitert → „Anderen Anwendungen auf diesem Computer erlauben, mit Zotero zu kommunizieren“.
5. **Zotero offen lassen,** solange du in Lamella Volltexte liest.

Danach öffnest du das Paket der Leitung wie gewohnt; im Volltext-Screening steht das PDF neben dem Eintrag. In Lamella musst du nichts verknüpfen.

Lamella vergleicht jede Datei mit der Prüfsumme, die beim Zuordnen gespeichert wurde. Hat jemand das PDF in Zotero ersetzt, zeigt die App das an, statt eine andere Fassung zu öffnen. Die Leitung ordnet die neue Datei dann neu zu und schickt ein neues Paket.

Nur Mitglieder der Gruppe kommen an die PDFs. Wer ohne Zotero arbeitet, bekommt die Dateien auf anderem Weg: über einen geteilten Ordner oder als Datei von der Leitung (siehe unten).

## Im Team verteilen (ab Version 0.6.1)

Ohne gemeinsame Bibliothek und ohne geteilten Ordner packt die Leitung die beschafften Volltexte in **eine verschlüsselte Datei** (`.ortfiles`):

1. **Leitung:** Gruppe „Im Team verteilen“ → Empfänger wählen (oder alle) → **„Datei erstellen …“**. „Nur noch nicht verschickte“ packt nur, was seit der letzten Datei dazugekommen ist.
2. Die Datei auf einem beliebigen Weg weitergeben. Öffnen kann sie nur, wer als Empfänger genannt ist.
3. **Mitglied:** erst das aktuelle Paket einlesen, dann **„Datei einlesen …“**. Lamella prüft jede PDF gegen die Prüfsumme im Log und legt sie in den Datenordner der App. Danach brauchst du weder Ordner noch Literaturverwaltung.

Ob du Volltexte im Team teilen darfst, hängt von Lizenz und Land ab; die Verantwortung liegt bei dir. Lamella verschickt nichts von selbst.

## Nicht beschaffbar

Ein Eintrag ohne Volltext bekommt den Status „nicht beschaffbar“ mit einem Grund. Er erscheint im Flussdiagramm unter „nicht beschaffbar“.

## Im Volltext lesen und markieren

Im Volltext-Screening und bei der Extraktion steht das PDF neben dem Eintrag.

- **Markieren:** Text auswählen, Farbe wählen oder „Kommentieren“ für eine Notiz dazu. Die Markierung liegt im Log, nicht im PDF.
- **Weiterverwenden:** Neben den Farben stehen „Kopieren“ und bei der Extraktion „In „Feld“ übernehmen“ samt einer Auswahl aller Textfelder des Formulars. Das geht direkt mit der Auswahl, ohne sie vorher zu markieren; übernommener Text wird zugleich markiert. Siehe [[Extraktion und Bewertung|Extraktion-und-Bewertung]].
- **Sichtbarkeit:** Deine eigenen Markierungen siehst du immer. Die der anderen erst, wenn die Stufe entblindet ist.
- **Begriffe:** Schlagwörter und Begriffe des Reviews sind auch im Volltext hervorgehoben.
- **Neue Datei:** Wird einem Eintrag eine andere Datei zugeordnet, bleiben alte Markierungen erhalten und sind als veraltet gekennzeichnet.

## Später gefundene Volltexte

Fehlen noch Volltexte, etwa aus der Fernleihe, muss das Screening nicht warten:

1. Die Leitung gibt die Station frei: unter „Ablauf“ bei „Volltexte beschaffen“ **„Übersteuern …“** mit einem Grund. Die Freigabe steht mit Grund und Datum in der Liste der Abweichungen.
2. Die erste Runde des Volltext-Screenings bekommt alle Einträge, deren Volltext schon da ist.
3. Sind die übrigen Volltexte da und die erste Runde geschlossen, öffnet die Leitung eine **Folgerunde**. Sie bekommt nur die Einträge, die in keiner früheren Runde waren.

Der Methodentext nennt beide Runden.
