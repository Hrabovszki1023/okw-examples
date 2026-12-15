---
source_hash: 56b9cd3655a2
---

# Memorize and Reuse

| | |
|---|---|
| **Fights NOISE by** | DRY – Parameterisation |
| **Serves mindset** | [Autonomous Test Cases](../grundlagen/autonome-testfaelle.md) |
| **Applies to** | all libraries with `Memorize*` keywords (REST, SSH, Telnet, Kafka, GUI) |

## Problem

A test step returns a value that a later step needs: a token, a
created ID, a host name. Without a pattern the value is hard-coded in
the test (breaks on the next run) or passed around via Robot variables
and helper keywords (NOISE in the test).

## Solution

The value is memorized under a key with a `Memorize*` keyword and
later inserted into any parameter with `$MEM{KEY}`. The value is
created within the test itself – the test stays autonomous.

## Before / After

**Before** – token hard-coded in the test, invalid after expiry:

```robot
RESTSetHeader    Authorization    Bearer eyJhbGciOiJIUzI1NiIs...
```

**After** – token created in the test, memorized and inserted:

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

## Rules

- `$MEM{KEY}` is replaced **before** token evaluation
  (see [Tokens and Match Modes](../grundlagen/tokens-und-match-modes.md)).
- A missing key fails immediately – no silent fallback.
- Pass values only within **one** test case. Passing values between
  test cases chains tests and violates the mindset
  [Autonomous Test Cases](../grundlagen/autonome-testfaelle.md).

## Runnable Example

- Test: [REST_DummyJSON.robot](https://github.com/Hrabovszki1023/okw-examples/blob/master/rest-api/dummyjson/tests/REST_DummyJSON.robot) (test cases "Authentifizierter Zugriff Auf Profil" and "Token Refresh")

## Related Patterns

- Basics: [Tokens and Match Modes](../grundlagen/tokens-und-match-modes.md)
- Special libraries: [REST API](../spezial/rest-api.md), [SSH](../spezial/ssh.md)
