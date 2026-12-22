# TreXCode

**A three-valued programming language where guesses stay guesses until testing settles them.**

Most languages force a program to pretend it knows. A sensor that has not answered, an AI model's guess, two records that disagree — all of it has to be stored as *something*, so uncertainty is quietly laundered into confident values. Downstream code cannot tell a proven fact from a hopeful guess.

TreXCode is built on three values instead of two: **true**, **false**, and **X**.

## Core ideas

- **X is an open question**, not just "unknown." It holds infinite possibility until something settles it.
- **Observation is not proof.** Observing X draws out one candidate possibility. The candidate stays pending, marked unproven, until a declared tester rules on it.
- **Failed candidates die; X remembers.** A candidate that fails testing is ruled out permanently, and the dead end stays in the question's history.
- **Success settles.** A candidate that passes testing settles the question. A settled answer never reopens — if the world changes, a new question opens beside it, carrying the history that led to it.
- **Provisional use is opt-in.** Unproven candidates cannot be used by default. Explicit provisional use is allowed, and the unproven mark spreads to everything built on it.
- **Contradiction is carried, not hidden.** Competing candidates can be held openly in contest instead of one silently winning.
- **Agreement is strength, not proof.** Independent sources backing a candidate add strength, but no amount of agreement settles a question. Only testing settles.
- **Irreversible actions require tested truth.** Sending, spending, and deleting cannot rest on a pending guess — only on settled truth, or a named human override on the record.

## Where it fits

TreXCode is aimed at programs that must act before the world has finished answering: AI systems, sensors and home automation, financial and medical decision code, sync and conflict resolution, and scientific tooling.

It is not aimed at everything. Calculators, renderers, and raw arithmetic gain little from it and would pay its weight for nothing.

## Status

TreXCode is in the **design phase**. The language design, core semantics, and safety model are documented; the first implementation (a Python-hosted proof of the core semantics) is next.

## Design document

The full design document covers the core design, gates, language basics, the safety and authority model, audit findings and fixes, prior art, use cases, limitations, and open questions:

**[TreXCode Design Document (PDF)](trexcode-design-document.pdf)**

## Feedback

Thoughts are welcome — especially:

- Anything unclear
- Anything that seems wrong, above all any remaining way a guess could quietly become a fact
- Where you would or would not use it
- What is missing

Please open an issue with your thoughts.
