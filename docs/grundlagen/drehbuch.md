---
source_hash: c5d7098ad15f
---

# The Test Case as a Shooting Script

> **A test case is a shooting script.** Everything it needs is in it.
> It is performed exactly as written. At the first deviation: **"Cut!"**

!!! note "Not the Screenplay Pattern"
    This page describes a mindset, not the *Screenplay Pattern* known
    from Serenity BDD (actors, tasks, abilities). German original term:
    *Drehbuch*.

## The Mindset

A test case describes exactly how a sequence has to happen – step by
step, without leeway. Every deviation from the expected sequence leads
to an **immediate abort**.

This is not stubbornness but signal clarity: as soon as a test case
deviates from its script, it is unclear whether it still checks the
original aspect. The state is unknown, every further statement
uncertain. Follow-up failures then arise because the system is not in
the expected state – not because the software is defective. **The cause
is the first failure; everything after it is NOISE.**

## Script Instead of Transcript

| | Transcript | Shooting script |
|---|---|---|
| Created | **after** the run (recording) | **before** the run (specification) |
| Describes | what **did** happen | what **must** happen |
| On deviation | is recorded along with it | abort: "Cut!" |
| Typical | capture & replay, recorded click sequences | OKW test case built from low-level keywords |

A transcript records what happened by chance while recording,
including detours and accidents. A script defines what is supposed to
happen from a business point of view. Only the script has a test
intent.

## Four Aspects

| Aspect | Meaning | In detail |
|---|---|---|
| **Everything is in it** | The test case itself establishes test data, initial state and environment | [Autonomous Test Cases](autonome-testfaelle.md) |
| **"Cut!" at the first deviation** | The first failure ends the test | [Strong Signal – property 2](strong-signal.md#2-the-first-failure-ends-the-test) |
| **No improvisation** | Fixed sequence, no control logic in the test case | [Strong Signal – property 5](strong-signal.md#5-flat-structure) |
| **Every performance the same** | Same inputs, same sequence, same result | [Strong Signal – property 7](strong-signal.md#7-deterministic-inputs) |

## No Rescue Attempts

An actor who departs from the text is not "rescued" – the scene is
cut. In the same way, a test case has **no automatic workarounds**.

Every additional piece of logic meant to rescue the run is itself
**another potential source of NOISE**: it can fail, it must be
maintained, and it hides the actual cause.

> **NOISE is eliminated, not bypassed with additional code.**

The cause belongs where it arises: in the test environment, in the
testability of the system or – once – in the library. Not in every
single test case.

A test environment contains only what the test needs. If a disturbing
factor cannot be switched off, that is a
[testability defect](testbarkeit.md), not a reason for rescue logic.

| Rescue attempt | Why it hurts |
|---|---|
| Automatically closing unexpected dialogs | The dialog may be exactly the defect the test is meant to find |
| Ignoring unexpected messages | The test turns green although the system behaves differently |
| `Run Keyword And Ignore Error`, `TRY` / `EXCEPT` | Hidden recovery logic, the result is no longer unambiguous |
| Retrying until it works | Instability is hidden instead of reported |

## "Cut!" in OKW

| Situation | Behaviour |
|---|---|
| `VerifyValue` & co. find a different value | Abort after polling times out, message with expected and actual |
| `ExecuteRemote` returns an exit code ≠ 0 | Abort |
| `RESTVerifyStatus` expects 200, receives 500 | Abort |
| A step is deliberately irrelevant | Hide it explicitly with `$IGNORE`, not with `IF` |
| A failure is expected from a business point of view | Explicitly in the script: `ExecuteRemoteAndContinue` + `VerifyRemoteExitCode` |

Continuing after a deviation only happens if it **is in the script** –
never as a silent safety net.

## Checklist

- Is everything the test case needs in the test case or its setup?
- Does the test abort at the first failure?
- Is there no `Run Keyword And Continue On Failure`, no `Run Keyword And Ignore Error`, no `TRY` / `EXCEPT`?
- Is there no automatic handling of unexpected dialogs or messages?
- Is expected failure behaviour written down explicitly as a step?

## Related Pages

| Page | Relation |
|---|---|
| [Signal vs. NOISE](signal-vs-noise.md) | Overarching mindset: follow-up failures are NOISE |
| [Autonomous Test Cases](autonome-testfaelle.md) | "Everything is in it" in detail |
| [Strong Signal](strong-signal.md) | Abort, flat structure, deterministic inputs in detail |
| [Patterns](../muster/index.md) | Concrete solutions serving this mindset |
