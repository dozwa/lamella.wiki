<p align="center"><img src="images/lamella-logo.jpg" alt="Lamella" width="420"></p>

Lamella ist eine App für Mac, Windows und Linux für das Screening und die Extraktion in Scoping Reviews und Systematic Reviews. Dieses Handbuch beschreibt die Bedienung. Es gilt für Version 0.6. **In English:** [[User guide|User-guide]].

> **Alpha:** Lamella ist eine frühe Fassung und noch an wenigen Reviews erprobt; die App nennt den Stand unten in der Seitenleiste. Fehler bitte über „Fehler melden“ in der App mitteilen.

> **Kurz gesagt**
> - **Kein Server, kein Konto.** Jede Person hat die App und eine eigene Kopie des Reviews. Entscheidungen reisen als Dateien oder über einen gemeinsamen Ordner.
> - **Jede Entscheidung ist signiert** und lässt sich nachträglich nicht ändern, nur durch eine neue ersetzen.
> - **Der Ablauf kommt aus einer Vorlage** (JBI Scoping Review, Systematic Review, Rapid Review und weitere). Er besteht aus Schritten, den Stationen; eine Station öffnet sich erst, wenn die vorige ihre Prüfung besteht.
> - **Neu hier?** Erst [[Installieren und erster Start|Installieren-und-erster-Start]], dann das Lernmodul [[Schnelles Review allein|Lernmodul-Schnelles-Review]] (ab Version 0.7.0), in dem du ein kleines Review selbst durchführst, oder der Rundgang [[Erste Schritte|Erste-Schritte]] an fertigen Beispielen. Unbekannte Wörter erklärt das [[Glossar|Glossar]].

![Die Übersicht mit den eigenen Reviews](images/uebersicht.png)

## Was möchtest du tun?

| Ich möchte … | Seite |
|---|---|
| die App installieren und meine Identität anlegen | [[Installieren und erster Start|Installieren-und-erster-Start]] |
| Lamella an einem Beispiel kennenlernen | [[Erste Schritte|Erste-Schritte]] |
| ein kleines Review selbst durchspielen (20 Minuten, ab Version 0.7.0) | [[Lernmodul: Schnelles Review allein|Lernmodul-Schnelles-Review]] |
| die Zusammenarbeit zu zweit üben, auch allein (ab Version 0.7.0) | [[Lernmodul: Scoping Review zu zweit|Lernmodul-Scoping-Review-zu-zweit]] |
| ein Review anlegen und einrichten | [[Ein Review einrichten|Ein-Review-einrichten]] |
| die Suche festhalten, Treffer einlesen, Dubletten klären | [[Suche, Import und Dubletten|Suche-Import-und-Dubletten]] |
| Titel und Abstracts oder Volltexte screenen | [[Screening|Screening]] |
| Volltexte zuordnen und darin markieren | [[Volltexte|Volltexte]] |
| Daten extrahieren oder Studien bewerten | [[Extraktion und Bewertung|Extraktion-und-Bewertung]] |
| mit anderen zusammenarbeiten | [[Im Team arbeiten|Im-Team-arbeiten]] |
| eine KI vorschlagen lassen | [[KI einrichten und nutzen|KI-einrichten-und-nutzen]] |
| Flussdiagramm, Methodentext und Tabellen ausgeben | [[Bericht, Registrierung und Reproduktionspaket|Bericht-Registrierung-und-Reproduktionspaket]] |
| verstehen, was Kappa und die anderen Kennzahlen sagen | [[Kennzahlen verstehen|Kennzahlen-verstehen]] |
| belegen, dass nichts verändert wurde | [[Nachweis|Nachweis]] |
| ein Wort nachschlagen | [[Glossar|Glossar]] |
| wissen, was die App wohin sendet | [[Datenschutz|Datenschutz]] |
| einen Fehler melden | [[Fragen und Fehler|Fragen-und-Fehler]] |

## So läuft ein Review

```mermaid
flowchart LR
    A["Einrichten<br/>Vorlage, Regeln, Team, Kriterien"] --> B["Suche und Import"]
    B --> C["Pilot"]
    C --> D["Titel/Abstract"]
    D --> E["Volltexte"]
    E --> F["Extraktion<br/>und Bewertung"]
    F --> G["Bericht"]
```

## Wo die Methode erklärt ist

Dieses Handbuch erklärt die Bedienung. Die Methode selbst, also was JBI, Cochrane oder PRISMA an einer Stelle verlangen, erklärt die App, passend zum Review-Typ:

- **„?“ oben rechts** auf jeder Seite eines Reviews öffnet die Einträge, die zur offenen Seite oder Station gehören: etwa beim Pilot, wie groß die Stichprobe sein soll und was bei zu wenig Übereinstimmung zu tun ist.
- Der Bereich **Leitlinie** im Review zeigt alle Einträge der Reihe nach, jeweils mit Quelle und Link zum Original.

Wer neu in Reviews ist, liest am besten die Leitlinie einmal ganz, bevor das eigene Review beginnt.

## Rollen

| Rolle | Darf |
|---|---|
| Leitung | alles: einrichten, Stufen öffnen und schließen, Konflikte klären, Pakete verteilen |
| Admin | verwaltet das Review mit der Leitung |
| Reviewer | abstimmen, extrahieren, markieren |
| Lesend | ansehen |

Was du als Erstes tust, hängt von deiner Rolle ab: Als **Leitung** legst du das Review an ([[Ein Review einrichten|Ein-Review-einrichten]]). Als **Mitglied** schickst du der Leitung deine Identitätsdatei und wartest auf ein Paket ([Als Mitglied: der kurze Weg](Im-Team-arbeiten#als-mitglied-der-kurze-weg)). **Allein** bist du Leitung und einzige Person, die abstimmt ([Allein arbeiten](Ein-Review-einrichten#allein-arbeiten)).
