# Muster

Die [Grundlagen](../grundlagen/signal-vs-noise.md) erklären, **wie man
denkt**. Dieses Kapitel zeigt, **wie man ein konkretes Problem löst**.
Jedes Muster ist kurz und verweist für die Tiefe auf Grundlagen,
Bibliotheken und lauffähige Beispiele in
[okw-examples](https://github.com/Hrabovszki1023/okw-examples).

## Drei Ebenen

| Ebene | Frage | Ort im Handbuch |
|---|---|---|
| **Denkweise** | Wie denke ich? | [Grundlagen](../grundlagen/signal-vs-noise.md) |
| **Mittel** | Womit bekämpfe ich NOISE? | Tabelle [Mittel](#mittel) unten |
| **Muster** | Wie löse ich Problem X konkret? | dieses Kapitel |

Die Kette lautet: **Denkweise → Mittel → Muster → Bibliothek → Beispiel.**

## Denkweisen

| Denkweise | Grundlagen-Seite |
|---|---|
| Signal vs. NOISE (Kern) | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| Der Testfall als Drehbuch | [Drehbuch](../grundlagen/drehbuch.md) |
| Strong Signal | [Strong Signal](../grundlagen/strong-signal.md) |
| Autonome Testfälle | [Autonome Testfälle](../grundlagen/autonome-testfaelle.md) |
| Idempotenz | [Idempotenz](../grundlagen/idempotenz.md) |
| Testbarkeit | [Testbarkeit](../grundlagen/testbarkeit.md) |
| Bausteine statt Gebäude (nur Low-Level-Keywords in Bibliotheken) | [Keywords](../grundlagen/keywords.md) |

## Mittel

Treibende Kraft ist immer die **Vermeidung von NOISE**. Das häufigste
Mittel ist **DRY** (*Don't Repeat Yourself*) in vier Formen:

| DRY-Form | Prinzip | OKW-Beispiel |
|---|---|---|
| **DRY – Referenz** | Ein abstrakter Name, x-fach verwendet, zeigt auf genau einen konkreten Wert | `Anmelden` → `{ css: '[data-test="login-button"]' }` |
| **DRY – Template** | Gemeinsames einmal als Vorlage, Abweichungen werden überschrieben | eigene Widget-Klasse |
| **DRY – Komposition** | Teile einmal definieren und zusammensetzen | `!include`, `Allpages.yaml` |
| **DRY – Parametrisierung** | Eine Definition für viele Ausprägungen | `SetContext`, `$MEM{KEY}` |

Nicht jedes Mittel ist DRY:

| Mittel | Prinzip | OKW-Beispiel |
|---|---|---|
| **Trennung** | NOISE an einen eigenen Ort verlagern | Passwort in `~/.okw/secrets.yaml`, `OnFailNOISE` |
| **Explizitheit** | Absicht als Token statt als Steuerlogik | `$IGNORE` statt `IF` |
| **Synchronisation** | Auf einen Zustand warten statt auf eine feste Zeit | Polling in `Verify*` statt `Sleep` |
| **Isolation** | Keine versteckten Abhängigkeiten zwischen Tests | Testdaten im Test selbst anlegen |

## Musterkatalog

| Muster | NOISE-Bekämpfung durch | Dient der Denkweise | Gilt für | Status |
|---|---|---|---|---|
| [Fachname statt Technik-ID](fachname-statt-technik-id.md) | DRY – Referenz | Signal vs. NOISE | GUI | ✅ |
| [Wiederholende Struktur](wiederholende-struktur.md) | DRY – Parametrisierung | Signal vs. NOISE | Web, Swing | ✅ |
| [Merken und wiederverwenden](merken-und-wiederverwenden.md) | DRY – Parametrisierung | Autonome Testfälle | alle | ✅ |
| Modulare Seiten (`Allpages`) | DRY – Komposition | Signal vs. NOISE | Web | geplant |
| Eigene Widget-Klasse | DRY – Template | Signal vs. NOISE | GUI | geplant |
| Verbindungsvorlage (`extends`) | DRY – Template | Signal vs. NOISE | Telnet, SSH, … | geplant |
| Exit-Code über Textstrom | DRY – Referenz | Strong Signal | Telnet | geplant |
| Adapter statt Proxy | DRY – Referenz | Bausteine statt Gebäude | Bibliotheksautoren | geplant |
| Vorbereiten → Ausführen → Prüfen | Trennung | Strong Signal | REST, SSH, Telnet, Kafka | geplant |
| Setup-Fehler ist NOISE (`OnFailNOISE`) | Trennung | Strong Signal | GUI | geplant |
| Passwörter außerhalb des Repositorys | Trennung + DRY – Referenz | Signal vs. NOISE | SSH, Telnet, REST | geplant |
| Schritt ausblenden mit `$IGNORE` | Explizitheit | Signal vs. NOISE | alle | geplant |
| Polling statt Sleep | Synchronisation | Testbarkeit | alle `Verify*` | geplant |
| Bereinigen am Testanfang | Isolation | Autonome Testfälle, Idempotenz | alle | geplant |
| Testdaten im Test anlegen | Isolation | Autonome Testfälle | alle | geplant |
| Eindeutige Testdaten | Isolation + DRY – Parametrisierung | Autonome Testfälle | alle | geplant |

## Aufbau eines Musters

Jede Musterseite folgt derselben Vorlage:

| Abschnitt | Inhalt |
|---|---|
| **Problem** | Welcher NOISE ohne das Muster entsteht |
| **NOISE-Bekämpfung durch** | Mittel aus der Tabelle oben |
| **Dient der Denkweise** | Verweis auf die Grundlagen |
| **Lösung** | Ein bis drei Sätze |
| **Vorher / Nachher** | Kurzer Code-Vergleich |
| **Gilt für** | Bibliotheken |
| **Lauffähiges Beispiel** | Link in okw-examples |
| **Verwandte Muster** | Querverweise |
