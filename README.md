# MG8 / `.mg8`

**MG8 / MGate** is Nicholas Hartman / American Milestone Inc.'s portable container format and general-purpose engineering standard for independently verifiable, bounded gated execution. An engineer binds policy, context, orchestration and the audit record without having to invent a new file family for every workflow.

## MG8 engineering standard — ownership and responsibilities

MG8 is a portable engineering standard for gated execution, not a domain-specific compliance platform. The container format, runtime and conformance suite are the common engineering contract; the rules and decisions remain with the parties that own them.

| Seat | Owns / controls | Responsibility |
|---|---|---|
| **Rule owner** | `.g8son` — signed, versioned gate definitions | Writes and approves the gates and required coverage. The rule owner does not operate the independent checking process. |
| **Context provider** | `.gst` — structured state, request and evidence | Supplies the context and evidence, never the rule owner's gates. |
| **Operator** | MG8 runtime; resolved `.ork` under the approved profile | Runs the gates in the prescribed sequence and writes the `.qson` record. Does not rewrite the rules or approve the final action. |
| **Container distributor** | `.mg8` — portable execution unit | Binds and exchanges the authorized gate, context, orchestration and trace resources. |
| **Decision authority** | Final approval or release | Retains authority over the consequential action. Admission by MG8 does not itself authorize release. |
| **Independent reviewer** | Authorized container and replay material | Re-runs the checks and verifies the runtime-generated QSON against the bound policy and context, rather than relying on an application self-attestation. |

The rule owner and operator occupy distinct seats when independent operation is claimed. Independence does not require third-party hosting; it requires separation of control and the ability of an authorized reviewer to re-run the declared checks. The runtime runs the gates and **writes** QSON; QSON is the audit record, not the executable gate program.

Case dispositions under the proposed profile are **ADMITTED**, **HELD**, or **NEEDS_MORE** (with the specific evidence gap). The base G8SON gate results remain PASS, FAIL and INTERMEDIATE.

[Policy authority and independent replay profile v0.1](https://github.com/nhartman000/mg8/blob/main/spec/policy_authority_replay_v0.1.md) · [Compatibility and named profiles](https://github.com/nhartman000/mg8/blob/main/docs/COMPATIBILITY.md) · [Format authorities](https://github.com/nhartman000/mg8/blob/main/docs/REPOSITORY_AUTHORITY.md)

An executable MG8 enforcement runtime implementation exists and is available for technical evaluation on request. The profile's cross-implementation conformance suite is a specified development target; current runtime and schema tests cover their declared implementation profiles, not universal certification.

> **Scope:** The container binds the control inputs and evidence; it does not itself prove that a gate was correct, authorize an external action or guarantee that a historical run occurred.

The `.mg8` file/unit binds structured state, constraints, orchestration, conditional transform eligibility, and an auditable transformation ledger into a discrete composable unit.

## Canonical compatibility and repository authority

Use the [pinned compatibility matrix](docs/COMPATIBILITY.md) and [repository authority map](docs/REPOSITORY_AUTHORITY.md) before selecting an implementation. They distinguish current format authorities, named executable profiles, prompt-only/historical adapters and unsupported grammar. The machine registries live in [`registry/`](registry/), with positive and expected-negative schema fixtures checked in CI.

## File family

```text
.mg8pk   package / distribution container for one or more .mg8 units
.mg8     bounded execution unit / container
.ork     orchestration: order, dependencies, branches, loops, entry flow
.gst     structured state, context, constraints, and state-detection data
.g8son   bounded conditional gate/operator definitions
.qson    immutable execution / transformation trace records
```

The intended execution relationship is:

```text
.mg8pk
  ↓ system.ork
.mg8
  ↓ flow.ork
.gst state/context
  ↓
.g8son gate / transform eligibility
  ↓
.qson trace / realized transformation record
```

At unit scope, `flow.ork` selects and orders the `.gst` and `.g8son` resources used by the `.mg8` unit and defines when execution events are written to `.qson`.

## Core distinction

MG8 is **not** a Boolean-gate language. `AND`, `OR`, `NAND`, etc. may be representable as particular gate behaviors, but they do not define the `.mg8` architecture.

The core model is:

```text
structured state
    ↓
constraint / context resolution
    ↓
conditional transform eligibility
    ↓
ordered execution
    ↓
realized state transition
    ↓
immutable trace
```

## Identity and trace semantics

File identity, gate identity, and execution identity are distinct.

A `.g8son` file may contain multiple gates. Every gate execution attempt receives its own event-level `trace_id`, so repeated execution of the same gate produces distinct trace events.

## `.gst` state role

`.gst` is the state/context layer. It carries the structured state against which gates are evaluated. The broader MG8 state model includes current-state and prior-state continuity, with state-detection semantics kept distinct from the gate/operator layer.

## Repository structure

- [`spec/mg8_v1.md`](spec/mg8_v1.md) — canonical `.mg8` specification
- [`schema/mg8.schema.json`](schema/mg8.schema.json) — current `.mg8` manifest/schema contract
- [`examples/basic.mg8`](examples/basic.mg8) — minimal `.mg8` unit example
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — unit/runtime architecture
- [`docs/FILE_FAMILY.md`](docs/FILE_FAMILY.md) — cross-repository file-family registry and authority map
- [`docs/ORK.md`](docs/ORK.md) — ORK engineering-standard landing page (intended standalone name: `mg8-ork`)
- [`spec/ork_reference_profile.md`](spec/ork_reference_profile.md) — interim `.ork` orchestration reference profile
- [`spec/policy_authority_replay_v0.1.md`](spec/policy_authority_replay_v0.1.md) — policy-owner / operator separation, replay and conformance requirements
- [`spec/mg8pk_v1.md`](spec/mg8pk_v1.md) — baseline `.mg8pk` package-role specification
- [`docs/PROVENANCE.md`](docs/PROVENANCE.md) — provenance and scope boundary

Dedicated current format repositories:

- GST: https://github.com/nhartman000/gst
- G8SON: https://github.com/nhartman000/g8son
- QSON: https://github.com/nhartman000/qson
- Reference runtime: https://github.com/nhartman000/mg8-engine

## Response-contract examples and measured repeatability

The opt-in [response-contract profile](docs/RESPONSE_CONTRACTS.md) binds GST globals/facts and G8SON atomic requirements into a model-facing response contract. The [simple, ordered and grammar examples](examples/response-contracts/) preserve the tested conditions.

[Published live evidence](experiments/response-contracts/README.md) retains both the original divergent batch and the revised batch: each revised contract produced three byte-identical responses in three fresh calls, without temperature, seed or answer reuse. This is a finite observed result, not a guarantee of deterministic inference. The existing canonical format contracts are unchanged.

## Specification status

This repository is the authority for the `.mg8` unit and the current cross-file family registry.

The roles of `.ork` and `.mg8pk` are established, but standalone repositories/full grammars for them are not yet present in the connected GitHub account. Their documents here are therefore explicitly versioned as interim/baseline specifications rather than silently inventing a finished universal grammar.

## License

Copyright (c) 2026 American Milestone Inc. All rights reserved. Original code and independently authored specifications are publicly viewable for evaluation only — see [LICENSE](LICENSE). Copies obtained earlier under the previous MIT license keep the rights that license granted.
