# Der Testfall als Drehbuch

> **Ein Testfall ist ein Drehbuch.** Alles, was er braucht, steht drin.
> Er wird genau so gespielt. Bei der ersten Abweichung heißt es: **„Cut!“**

!!! note "Nicht das Screenplay Pattern"
    Diese Seite beschreibt eine Denkweise, nicht das aus Serenity BDD
    bekannte *Screenplay Pattern* (Actors, Tasks, Abilities). Englischer
    Begriff im Handbuch: *Shooting Script*.

## Die Denkweise

Ein Testfall beschreibt exakt, wie ein Ablauf stattzufinden hat –
Schritt für Schritt, ohne Spielraum. Jede Abweichung vom erwarteten
Ablauf führt **sofort zum Abbruch**.

Das ist keine Sturheit, sondern Signalklarheit: Sobald ein Testfall von
seinem Drehbuch abweicht, ist unklar, ob er noch den ursprünglichen
Aspekt prüft. Der Zustand ist unbekannt, jede weitere Aussage unsicher.
Folgefehler entstehen dann, weil das System nicht im erwarteten Zustand
ist – nicht, weil die Software defekt ist. **Die Ursache ist der erste
Fehler, alles danach ist NOISE.**

## Drehbuch statt Transkript

| | Transkript | Drehbuch |
|---|---|---|
| Entsteht | **nach** dem Ablauf (Aufzeichnung) | **vor** dem Ablauf (Vorgabe) |
| Beschreibt | was passiert **ist** | was passieren **muss** |
| Bei Abweichung | wird mit aufgezeichnet | Abbruch: „Cut!“ |
| Typisch | Capture & Replay, mitgeschnittene Klickfolgen | OKW-Testfall aus Low-Level-Keywords |

Ein Transkript hält fest, was beim Aufzeichnen zufällig geschah,
inklusive Umwege und Zufälle. Ein Drehbuch legt fest, was fachlich
geschehen soll. Nur das Drehbuch hat eine Prüfabsicht.

## Vier Aspekte

| Aspekt | Bedeutung | Ausführlich in |
|---|---|---|
| **Alles steht drin** | Testdaten, Ausgangszustand und Umgebung stellt der Testfall selbst her | [Autonome Testfälle](autonome-testfaelle.md) |
| **„Cut!“ bei der ersten Abweichung** | Der erste Fehler beendet den Test | [Strong Signal – Eigenschaft 2](strong-signal.md#2-der-erste-fehler-beendet-den-test) |
| **Keine Improvisation** | Fester Ablauf, keine Steuerlogik im Testfall | [Strong Signal – Eigenschaft 5](strong-signal.md#5-flache-struktur) |
| **Jede Aufführung gleich** | Gleiche Eingaben, gleicher Ablauf, gleiches Ergebnis | [Strong Signal – Eigenschaft 7](strong-signal.md#7-deterministische-eingaben) |

## Keine Rettungsversuche

Ein Schauspieler, der vom Text abweicht, wird nicht „gerettet“, die Szene
wird abgebrochen. Genauso gibt es im Testfall **keine automatischen
Workarounds**.

Jede zusätzliche Logik, die die Ausführung retten soll, ist selbst eine
**weitere potenzielle NOISE-Quelle**: Sie kann fehlschlagen, sie muss
gepflegt werden, und sie verdeckt die eigentliche Ursache.

> **NOISE wird abgestellt, nicht mit zusätzlichem Code umfahren.**

Die Ursache gehört dorthin, wo sie entsteht: in die Testumgebung, in die
Testbarkeit des Systems oder – einmalig – in die Bibliothek. Nicht in
jeden einzelnen Testfall.

Eine Testumgebung enthält nur, was der Test braucht. Lässt sich ein
Störfaktor nicht abstellen, ist das ein
[Testbarkeits-Mangel](testbarkeit.md), kein Anlass für Rettungslogik.

| Rettungsversuch | Warum er schadet |
|---|---|
| Unerwartete Dialoge automatisch wegklicken | Der Dialog kann genau der Fehler sein, den der Test finden soll |
| Unerwartete Meldungen ignorieren | Der Test wird grün, obwohl das System sich anders verhält |
| `Run Keyword And Ignore Error`, `TRY` / `EXCEPT` | Versteckte Recovery-Logik, das Ergebnis ist nicht mehr eindeutig |
| Wiederholen, bis es klappt | Instabilität wird verdeckt statt gemeldet |

## „Cut!“ in OKW

| Situation | Verhalten |
|---|---|
| `VerifyValue` & Co. finden einen anderen Wert | Abbruch nach Ablauf des Pollings, Meldung mit Soll und Ist |
| `ExecuteRemote` liefert einen Exit-Code ≠ 0 | Abbruch |
| `RESTVerifyStatus` erwartet 200, erhält 500 | Abbruch |
| Ein Schritt ist bewusst irrelevant | Explizit ausblenden mit `$IGNORE`, nicht mit `IF` |
| Ein Fehler ist fachlich erwartet | Explizit im Drehbuch: `ExecuteRemoteAndContinue` + `VerifyRemoteExitCode` |

Weitermachen nach einer Abweichung gibt es nur, wenn es **im Drehbuch
steht** – nie als stilles Sicherheitsnetz.

## Checkliste

- Steht alles, was der Testfall braucht, im Testfall oder in seinem Setup?
- Bricht der Test beim ersten Fehler ab?
- Gibt es kein `Run Keyword And Continue On Failure`, kein `Run Keyword And Ignore Error`, kein `TRY` / `EXCEPT`?
- Gibt es keine automatische Behandlung unerwarteter Dialoge oder Meldungen?
- Ist erwartetes Fehlverhalten ausdrücklich als Schritt formuliert?

## Zusammenhang

| Seite | Beziehung |
|---|---|
| [Signal vs. NOISE](signal-vs-noise.md) | Übergeordnete Denkweise: Folgefehler sind NOISE |
| [Autonome Testfälle](autonome-testfaelle.md) | „Alles steht drin“ im Detail |
| [Strong Signal](strong-signal.md) | Abbruch, flache Struktur, deterministische Eingaben im Detail |
| [Muster](../muster/index.md) | Konkrete Lösungen, die dieser Denkweise dienen |
