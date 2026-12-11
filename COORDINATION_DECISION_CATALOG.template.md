# Coordination Decision Catalog

**Status:** generic starter; replace examples and approve local policy before relying on it. This describes small deterministic decisions and the external bridges that supply facts or perform effects. It is not an execution engine or a substitute for the human operator.

## Design rule

Keep consequential policy decisions in small, inspectable functions over explicit inputs. Keep filesystems, chat, task ledgers, hardware queries, commands, and publication in adapters (“bridges”). A bridge may report what it observed; it may not silently grant authority or upgrade a claim.

A decision should return a structured verdict and reasons, for example:

```text
verdict: ALLOW | HOLD | ABORT
reason_codes: [explicit_approval_present, target_matches, preflight_fresh]
missing_or_failed: []
```

Unknown, stale, ambiguous, or malformed inputs fail closed to `HOLD` or `ABORT`, not to a guessed success.

## Islands

| Island | Explicit inputs | Rule | Output |
|---|---|---|---|
| **Status classification** | Source kind, source timestamp, owner, primary artifact link/hash, verifier/method, freshness policy | Keep verified fact, owner report, plan, inference, unknown, and stale distinct. A report without primary evidence stays a report. Missing/stale source never becomes verified by repetition. | Classification, freshness, provenance, unresolved gaps |
| **Action authorization** | Action type, exact target/version, human decision, scope/bounds, protected assets, required preflight, stop conditions | Allow only if explicit task-specific approval covers this exact action and all preconditions pass. Availability is not approval. Mismatch or stale preflight aborts. | `ALLOW`, `HOLD`, or `ABORT`, plus reasons and scope hash/reference |
| **Ownership routing** | Decision/action type, current roster, charter, reserved authorities | Route technical decisions to the workstream owner and reserved approvals to the operator. If authority is missing or ambiguous, escalate; do not infer it from a title. | Accountable next owner, required approver, escalation path |
| **Claim/evidence sufficiency** | Narrow claim, claim type, required artifacts, hashes, verification method, verifier identity/policy | Evidence must meet the claim's gate. A successful process step proves only that step. Same-identity verification remains advisory where policy requires independent review. | Open, supported, advisory, rejected, or verified state; explicit claim limits |
| **Portfolio rollup** | Current owner records, classifications, freshness window, dependencies | Summarize without upgrading reports to facts. Keep blocked, unknown, and stale visible; do not infer “on track” from silence. | Short status, caveat, next decision/action, last checked |
| **Publication gate** | Exact file set, full-history scan, data classification, links, license, human approval | Publish only an approved public-safe snapshot with a compatible license. Current-tree cleanliness alone is insufficient; check history and linked destinations. | `ALLOW`, `HOLD`, or `ABORT`, with files/risks requiring review |

## Bridges

Keep each bridge explicit about what it can and cannot establish.

| Bridge | Returns | Must not imply |
|---|---|---|
| File / repository reader | Bytes, path or URI, timestamp, digest, read errors | That the content is true, current, or approved |
| Chat / intercom | Sender identity as reported by transport, message, timestamp, thread | That an agent-reported operator approval is independently verified |
| Operator/task ledger | Recorded tasks, decisions, claims, evidence, and handoffs | That missing records did not happen, or that task status authorizes execution |
| Resource preflight | Device/service identity and availability at a timestamp | Permission to use the resource; availability expires and must be rechecked |
| Command / execution adapter | Exact command, environment, exit code, logs, outputs | Domain acceptance beyond the declared test |
| GitHub / publication adapter | Destination, visibility, commit and release result | That all linked/history content is safe unless the publication gate checked it |

Bridges should preserve raw outputs and errors with timestamps. They should not hide retries, silently replace failed evidence, or write policy decisions as side effects.

## Example test cases

Adapt these as table-driven tests for the adopter's policy:

1. Resource reports “free”; no explicit approval → **HOLD**.
2. Approval names candidate A; request targets candidate B → **ABORT**.
3. Approval allows one attempt; caller asks for a retry → **HOLD** and escalate.
4. Preflight UUID, source digest, or freshness does not match the approved scope → **ABORT** before dispatch.
5. Owner says “tests passed” but the log is missing → classify as **owner report**, not verified.
6. Artifact exists but its digest differs from the recorded manifest → evidence gate fails.
7. The same identity authors and verifies a claim under a policy requiring independent review → record **advisory**, not independent verification.
8. A workstream's source is beyond its freshness window → show **stale/unknown**, not “on track.”
9. A publication candidate includes an internal path or an unreviewed history/link → **HOLD** publication.

## Adoption worksheet

For every island the adopter keeps, record:

- **Decision owner:** [role/person]
- **Input schema:** [required fields, types, provenance]
- **Rule:** [short, deterministic rule]
- **Output:** [verdict/status and reason codes]
- **Bridge dependencies:** [read-only sources and effectful adapters]
- **Failure behavior:** [hold/abort/escalate]
- **Example tests:** [normal, missing, stale, mismatched, failure cases]
- **Review date:** [date]

Do not implement all islands by default. Start with the one or two decisions where ambiguity is costly; keep the rest as ordinary owner workflow until evidence shows more structure is useful.
