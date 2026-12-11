# The Peninsula Pattern: ISLANDS

An optional recommendation for making a consequential part of an imperfect system more dependable without requiring a wholesale rewrite.

## The idea

Keep the existing system as the mainland. Isolate important decisions as small, deterministic islands. Put networks, databases, clocks, retries, and other variable side effects in explicit bridges around those decisions. Connect the islands to the existing system incrementally—a peninsula, not a detached replacement.

## ISLANDS

- **I — Isolate** one consequential decision at a time.
- **S — Separate** the decision from I/O and side effects: plain inputs in, an explicit outcome out.
- **L — Leave** the surrounding system in place; do not make a useful improvement depend on a full rewrite.
- **A — Absorb** real-world variability in explicit, effectful bridges.
- **N — No hidden state:** pass relevant time, identifiers, and context explicitly.
- **D — Design** for failure cases first and test the decision directly.
- **S — Show** behavior as inspectable paths; extract and connect one island at a time.

## Guardrails

- Treat this as an optional technique, not a universal architecture rule.
- Keep bridges honest about external uncertainty; do not pretend the world is deterministic.
- Prefer a small useful improvement over architectural purity for its own sake.

## Credit

This is a concise adaptation inspired by Vinh Nguyen's [“The Peninsula Pattern: Functional Architecture in Imperfect Systems”](https://vinhtn.me/writing/the-peninsula-pattern-and-imperfect-code/). The **ISLANDS** acronym here is our mnemonic, not the article's own named acronym.
