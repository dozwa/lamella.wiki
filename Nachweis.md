# Nachweis

> **Kurz gesagt**
> - Jede Entscheidung ist ein signiertes Ereignis in einer Kette. Eine nachträgliche Änderung fällt auf.
> - **Zeitstempel** eines unabhängigen Dienstes belegen, wann ein Stand vorlag.
> - Das **Prüfwerkzeug** prüft ein Reproduktionspaket oder eine Review-Datei ohne die App.

![Der Bereich Nachweis](images/nachweis.png)

## Hash-Ketten prüfen

Im Bereich **Nachweis** prüft **„Jetzt prüfen“** Prüfsumme, Signatur und Lückenlosigkeit jedes Ereignisses. Das dauert wenige Sekunden.

## Zeitstempel

Die Signaturen belegen, **wer** entschieden hat. Die Zeitangaben stammen aber von den Rechnern des Teams. Ein Zeitstempeldienst nach RFC 3161 bestätigt von außen, dass ein Stand zu einem Zeitpunkt vorlag.

1. Trage unter **Einstellungen → Zeitstempel** die Adresse eines Dienstes ein, etwa den deiner Einrichtung oder ihres Forschungsnetzes. Die App bringt keinen mit.
2. Gestempelt wird in Reviews, die du leitest: beim Registrieren des Protokolls, beim Schließen einer Stufe, vor einem Reproduktionspaket und auf Knopfdruck.

An den Dienst geht nur ein Hashwert, kein Inhalt. Ein fehlgeschlagener Stempel blockiert nie die Arbeit; die App holt ihn nach.

Ein Zeitstempel lässt sich als `.tst`-Datei ausgeben und unabhängig prüfen, zum Beispiel mit `openssl ts -verify`.

## Das Prüfwerkzeug

`ort-verify` ist ein kleines Programm für die Kommandozeile (macOS, Linux, Windows). Es prüft ein Reproduktionspaket oder eine Review-Datei, ohne dass die App installiert ist:

```
ort-verify reproduktionspaket-2026-12-10/
ort-verify --owner-key <Fingerabdruck> --lang en paket.ortpub
```

Es prüft Hashes, Signaturen, Ketten, Rechte und Regeln, rechnet die Zahlen des Flussdiagramms nach und nennt die Abweichungen vom Protokoll. Mit `--owner-key` und `--member-key` prüft es zusätzlich, dass die Schlüssel zu den Fingerabdrücken passen, die das Team veröffentlicht hat.

| Ergebnis | Bedeutung |
|---|---|
| Rückgabewert 0 | alles in Ordnung |
| 1 | eine Prüfung ist fehlgeschlagen |
| 2 | die Datei ließ sich nicht lesen |

Das Prüfwerkzeug entsteht bei jedem Build des Projekts: als Artefakt `ort-verify-macos`, `ort-verify-linux` und `ort-verify-windows` an den Läufen unter [Actions](https://github.com/dozwa/lamella/actions), oder selbst gebaut mit `cargo build -p ort-verify --release`.

## Was der Nachweis nicht leistet

- Er zeigt, dass nichts **nachträglich** geändert wurde. Ob eine Entscheidung fachlich richtig war, zeigt er nicht.
- Ein Zeitstempel belegt, dass ein Stand **spätestens** zu einem Zeitpunkt vorlag. Die Kette der Zertifikate bis zu einer Wurzel prüft die App nicht.
