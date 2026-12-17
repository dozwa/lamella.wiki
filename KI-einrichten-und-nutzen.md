# KI einrichten und nutzen

> **Kurz gesagt**
> - KI ist ausgeschaltet, bis du sie einrichtest. Du wählst den Dienst selbst.
> - Ein KI-Vorschlag ist **nie eine Stimme**. Du entscheidest, und nur deine Entscheidung zählt.
> - Alles, was eine KI vorgeschlagen hat, steht im Log und im Methodentext.

## Einrichten

![Die KI-Einstellungen](images/ki-einstellungen.png)

Unter **Einstellungen → KI-Unterstützung**:

| Feld | Bedeutung |
|---|---|
| KI-Vorschläge | schaltet die Knöpfe auf der Screening-Seite und im Formular ein |
| Adresse | die Adresse einer OpenAI-kompatiblen Schnittstelle, etwa `http://localhost:11434/v1` für Ollama. Geht sie mit `http://` an einen Rechner außerhalb des eigenen Netzes, warnt die App: Schlüssel und Texte gingen dann unverschlüsselt durchs Internet. |
| Modell | der Name, wie ihn der Dienst erwartet |
| API-Schlüssel | liegt im Schlüsselbund des Macs bzw. in der Anmeldeinformationsverwaltung von Windows, nicht in den Einstellungen. Ein lokales Modell braucht meist keinen. |
| Verbindung testen | schickt eine kurze Probe |

Mit einem Modell auf dem eigenen Rechner (Ollama, LM Studio) verlässt nichts deinen Computer.

## Vorschlag im Screening

Auf der Screening-Seite fordert **„KI-Vorschlag“** (Taste `A`) einen Vorschlag für den offenen Eintrag an. Die KI bekommt Titel und Fragestellung des Reviews, die Kriterien der Stufe, Begriffe aus dem Begriffsverzeichnis und Titel und Abstract des Eintrags. Autoren, Zeitschrift und DOI gehen nur mit, wenn du es einschaltest.

Der Dialog zeigt Vorschlag und Begründung. **Enter** übernimmt ihn als deine Entscheidung, **Esc** lehnt ab. Die Anfrage lässt sich anhalten.

## Vorschlag zur Extraktion

Auf der Eingabeseite schlägt **„KI-Vorschlag aus dem Volltext“** Werte für die Felder vor, je Feld mit Zitat und Seite. Du wählst je Feld, was du übernimmst; vorangekreuzt ist nur, wo du noch nichts eingetragen hast. Ein Klick auf die Seite springt zur Stelle im Volltext.

Dabei geht der **Text des Volltexts** an den KI-Dienst. Prüfe, ob Lizenz und Vereinbarung mit dem Anbieter das zulassen.

## Was die Leitung festlegt

- **KI für ein Review ausschalten:** im Review unter „Einstellungen“ → „Für das ganze Team“. Das gilt für alle, sobald sie das nächste Paket eingelesen haben.
- **Eigene Prompts:** in den Einstellungen des Programms oder je Review.

## Ein KI-Screening von außen

Lief ein KI-Screening in einem anderen Werkzeug, liest die Leitung das Ergebnis auf der Seite der Stufe mit **„KI-Screening“** ein: Modell, Prompt, Zahl der Läufe und die Entscheidung je Eintrag. Es zählt nie als Stimme. In einer Stufe mit „eine Person mit Prüfung“ kann es aber eine zweite menschliche Stimme auslösen, wenn die KI einschließt, was die Person ausgeschlossen hat.

## Was im Bericht steht

Der Methodentext nennt je Station Modell, Zahl der Vorschläge und was damit geschah. Die Gruppe **„KI-Auswertung“** im Bericht vergleicht die Vorschläge mit den endgültigen Entscheidungen: Sensitivität, Spezifität, falsche Ausschlüsse, Kappa, jeweils mit Konfidenzintervall. Solange eine Stufe verblindet ist, zählt sie dabei nicht mit.
