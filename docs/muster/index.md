---
source_hash: c29c664ab211
---

# Patterns

The [Basics](../grundlagen/signal-vs-noise.md) explain **how to
think**. This chapter shows **how to solve a concrete problem**.
Each pattern is short and links to basics, libraries and runnable
examples in [okw-examples](https://github.com/Hrabovszki1023/okw-examples)
for depth.

## Three Levels

| Level | Question | Place in the manual |
|---|---|---|
| **Mindset** | How do I think? | [Basics](../grundlagen/signal-vs-noise.md) |
| **Means** | How do I fight NOISE? | Table [Means](#means) below |
| **Pattern** | How do I solve problem X concretely? | this chapter |

The chain is: **Mindset → Means → Pattern → Library → Example.**

## Mindsets

| Mindset | Basics page |
|---|---|
| Signal vs. NOISE (core) | [Signal vs. NOISE](../grundlagen/signal-vs-noise.md) |
| The test case as a shooting script | [Shooting Script](../grundlagen/drehbuch.md) |
| Strong Signal | [Strong Signal](../grundlagen/strong-signal.md) |
| Autonomous test cases | [Autonomous Test Cases](../grundlagen/autonome-testfaelle.md) |
| Idempotency | [Idempotency](../grundlagen/idempotenz.md) |
| Testability | [Testability](../grundlagen/testbarkeit.md) |
| Bricks, not buildings (only low-level keywords in libraries) | [Keywords](../grundlagen/keywords.md) |

## Means

The driving force is always **avoiding NOISE**. The most frequent
means is **DRY** (*Don't Repeat Yourself*) in four forms:

| DRY form | Principle | OKW example |
|---|---|---|
| **DRY – Reference** | An abstract name, used many times, refers to exactly one concrete value | `Anmelden` → `{ css: '[data-test="login-button"]' }` |
| **DRY – Template** | Common parts once as a template, deviations are overridden | own widget class |
| **DRY – Composition** | Define parts once and combine them | `!include`, `Allpages.yaml` |
| **DRY – Parameterisation** | One definition for many instances | `SetContext`, `$MEM{KEY}` |

Not every means is DRY:

| Means | Principle | OKW example |
|---|---|---|
| **Separation** | Move NOISE to a place of its own | password in `~/.okw/secrets.yaml`, `OnFailNOISE` |
| **Explicitness** | Intent as a token instead of control logic | `$IGNORE` instead of `IF` |
| **Synchronisation** | Wait for a state instead of a fixed time | polling in `Verify*` instead of `Sleep` |
| **Isolation** | No hidden dependencies between tests | create test data within the test |

## Pattern Catalogue

| Pattern | Fights NOISE by | Serves mindset | Applies to | Status |
|---|---|---|---|---|
| [Business Name Instead of Technical ID](fachname-statt-technik-id.md) | DRY – Reference | Signal vs. NOISE | GUI | ✅ |
| [Repeating Structure](wiederholende-struktur.md) | DRY – Parameterisation | Signal vs. NOISE | Web, Swing | ✅ |
| [Memorize and Reuse](merken-und-wiederverwenden.md) | DRY – Parameterisation | Autonomous test cases | all | ✅ |
| Modular pages (`Allpages`) | DRY – Composition | Signal vs. NOISE | Web | planned |
| Own widget class | DRY – Template | Signal vs. NOISE | GUI | planned |
| Connection template (`extends`) | DRY – Template | Signal vs. NOISE | Telnet, SSH, … | planned |
| Exit code over a text stream | DRY – Reference | Strong Signal | Telnet | planned |
| Adapter instead of proxy | DRY – Reference | Bricks, not buildings | library authors | planned |
| Prepare → Execute → Verify | Separation | Strong Signal | REST, SSH, Telnet, Kafka | planned |
| Setup failure is NOISE (`OnFailNOISE`) | Separation | Strong Signal | GUI | planned |
| Passwords outside the repository | Separation + DRY – Reference | Signal vs. NOISE | SSH, Telnet, REST | planned |
| Hide a step with `$IGNORE` | Explicitness | Signal vs. NOISE | all | planned |
| Polling instead of Sleep | Synchronisation | Testability | all `Verify*` | planned |
| Clean up at test start | Isolation | Autonomous test cases, Idempotency | all | planned |
| Create test data within the test | Isolation | Autonomous test cases | all | planned |
| Unique test data | Isolation + DRY – Parameterisation | Autonomous test cases | all | planned |

## Structure of a Pattern

Every pattern page follows the same template:

| Section | Content |
|---|---|
| **Problem** | Which NOISE arises without the pattern |
| **Fights NOISE by** | Means from the table above |
| **Serves mindset** | Link to the basics |
| **Solution** | One to three sentences |
| **Before / After** | Short code comparison |
| **Applies to** | Libraries |
| **Runnable example** | Link into okw-examples |
| **Related patterns** | Cross-references |
