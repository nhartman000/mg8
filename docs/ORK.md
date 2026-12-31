# MG8 ORK — `.ork` orchestration format

**ORK** is the MG8 engineering standard's runtime/controller orchestration format. It governs the position, sequencing, branching and bounded execution of the rule owner's gates against the context provider's GST. The operator runs the gates; the runtime writes the QSON record.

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

> **Scope:** ORK governs execution order and control; correct sequencing does not establish the correctness of the rules or the authenticity of external evidence.

## Format authority and status

The current [ORK/BONIT reference profile v0.3](../spec/ork_reference_profile.md) remains the authority for the invariant position and domain-workflow split; the block grammar is interim, and the named JSON profiles supported by particular runtime implementations are not the same grammar.

- The rule owner approves G8SON, required gate coverage and workflow authority.
- The context provider populates GST; it does not determine the gate sequence.
- The runtime/controller resolves the approved flow, order, branches and bounds and records material revisions to ORK.
- BONIT, where supported, identifies the domain-specific workflow/actor authority; G8SON retains conditional policy.
- The runtime writes QSON for every attempted gate and realized route. An authorized reviewer can re-run the same sequence using the declared supported profile, exact policy/context and captured evidence.

## Implementation and conformance

See the [MG8 policy authority and independent replay profile](../spec/policy_authority_replay_v0.1.md) for the proposed conformance contract and acceptance vectors, and the [compatibility matrix](COMPATIBILITY.md) for current named executable profiles. Unsupported grammar must be rejected, not silently guessed.

`mg8-ork` is the intended standalone repository name. Until that repository is created, this landing page and the existing ORK/BONIT reference specification remain in the canonical MG8 repository. No new license or format grammar is introduced.

