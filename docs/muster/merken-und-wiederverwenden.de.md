# Merken und wiederverwenden

| | |
|---|---|
| **NOISE-Bekämpfung durch** | DRY – Parametrisierung |
| **Dient der Denkweise** | [Autonome Testfälle](../grundlagen/autonome-testfaelle.md) |
| **Gilt für** | alle Bibliotheken mit `Memorize*`-Keywords (REST, SSH, Telnet, Kafka, GUI) |

## Problem

Ein Testschritt liefert einen Wert, den ein späterer Schritt braucht:
ein Token, eine angelegte ID, einen Hostnamen. Ohne Muster wird der Wert
fest in den Test geschrieben (bricht beim nächsten Lauf) oder über
Robot-Variablen und Hilfs-Keywords herumgereicht (NOISE im Test).

## Lösung

Der Wert wird mit einem `Memorize*`-Keyword unter einem Schlüssel
gemerkt und später mit `$MEM{SCHLÜSSEL}` in jedem Parameter eingesetzt.
Der Wert entsteht im Test selbst – der Test bleibt autonom.

## Vorher / Nachher

**Vorher** – Token fest im Test, ungültig nach Ablauf:

```robot
RESTSetHeader    Authorization    Bearer eyJhbGciOiJIUzI1NiIs...
```

**Nachher** – Token im Test erzeugt, gemerkt und eingesetzt:

```robot
RESTSelectEndpoint     /auth/login
RESTSetValue           username        emilys
RESTSetValue           password        emilyspass
RESTSendRequest        POST
RESTMemorizeValue      accessToken     TOKEN

RESTSelectEndpoint     /auth/me
RESTSetHeader          Authorization   Bearer $MEM{TOKEN}
RESTSendRequest        GET
RESTVerifyStatus       200
```

## Regeln

- `$MEM{KEY}` wird **vor** der Token-Auswertung ersetzt
  (siehe [Tokens und Match Modes](../grundlagen/tokens-und-match-modes.md)).
- Ein fehlender Schlüssel führt sofort zum Fehler – kein stiller Ersatzwert.
- Werte nur innerhalb **eines** Testfalls weitergeben. Werte zwischen
  Testfällen weiterzureichen verkettet Tests und verletzt die Denkweise
  [Autonome Testfälle](../grundlagen/autonome-testfaelle.md).

## Lauffähiges Beispiel

- Test: [REST_DummyJSON.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/rest-api/dummyjson/tests/REST_DummyJSON.robot) (Testfälle „Authentifizierter Zugriff Auf Profil“ und „Token Refresh“)

## Verwandte Muster

- Grundlagen: [Tokens und Match Modes](../grundlagen/tokens-und-match-modes.md)
- Spezial-Bibliotheken: [REST API](../spezial/rest-api.md), [SSH](../spezial/ssh.md)
