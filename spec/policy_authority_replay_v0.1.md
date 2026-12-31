# MG8 Engineering Standard — Policy Authority and Independent Replay Profile v0.1

**Author / steward:** Nicholas Hartman / American Milestone Inc.  
**Status:** Proposed engineering-standard profile, 2026-12-31. The requirements below define the conformance target; they are not a claim of certification, regulatory acceptance, or complete implementation by an existing runtime. The canonical v1 file schemas and existing named execution profiles remain unchanged.

## 1. Purpose

MG8 is a portable, domain-independent engineering standard for authoring, exchanging, executing and independently rechecking gated processes. Engineers can construct a policy service or constrained AI workflow without implementing a new file format, execution model and audit contract for each application.

The standard consists of the MGate container/file family, a conforming execution runtime, and a conformance suite against a declared release/profile. It does not prescribe the institution's substantive policy, replace its decision authority, or require it to publish proprietary rules.

> The customer supplies the context. The runtime checks it. The governing authority approves the action. MG8 supplies the checker and the independently verifiable execution record.

## 2. Separation of authority

The following shared ownership table is the central engineering contract, reproduced verbatim in the file-family landing pages.

| Seat | Owns / controls | Responsibility |
|---|---|---|
| **Rule owner** | `.g8son` — signed, versioned gate definitions | Writes and approves the gates and required coverage. The rule owner does not operate the independent checking process. |
| **Context provider** | `.gst` — structured state, request and evidence | Supplies the context and evidence, never the rule owner's gates. |
| **Operator** | MG8 runtime; resolved `.ork` under the approved profile | Runs the gates in the prescribed sequence and writes the `.qson` record. Does not rewrite the rules or approve the final action. |
| **Container distributor** | `.mg8` — portable execution unit | Binds and exchanges the authorized gate, context, orchestration and trace resources. |
| **Decision authority** | Final approval or release | Retains authority over the consequential action. Admission by MG8 does not itself authorize release. |
| **Independent reviewer** | Authorized container and replay material | Re-runs the checks and verifies the runtime-generated QSON against the bound policy and context, rather than relying on an application self-attestation. |

### Detailed artifact responsibilities

| Artifact / role | Responsible party | Responsibility |
|---|---|---|
| `.g8son` | Policy owner or authorized delegate | Authors, approves, versions and signs the gates and required gate coverage. Owns the rules, not the customer's answers. |
| `.gst` | Context provider (customer, applicant, application or authorized evidence source) | Supplies the case facts, structured state, request and evidence references. Does not grant itself permission or amend the rules. |
| `.ork` | Runtime/controller acting under the authorized profile | Resolves the execution sequence, position, bounds and routing; never changes policy to admit a case. |
| `.bonit` (where supported) | Policy/workflow authority | Declares the domain workflow, actor permissions and required coverage; does not silently supersede G8SON. |
| `.mg8` | Container author/distributor | Binds the declared state, gate, controller and trace resources into a portable unit. |
| `.mg8pk` | Package distributor | Composes/distributes units where a declared packaging profile supports it. |
| Operator | Independent operator of a declared MG8 runtime | Runs the policy owner's gates against supplied context and produces the runtime-generated record. Has no authority to rewrite the rules or approve the final action. |
| MG8 runtime | Runtime implementation, supplied independently of the rule-owning application | Executes the bound gate definitions; validates authority and inputs; writes QSON. It does not execute QSON as a policy language. |
| `.qson` | Runtime-generated execution record | Captures ordered attempts, evidence, results, routing and revisions for independent verification and replay. |
| Final action authority | Institution / authorized decision maker | Retains approval of the action or release. A runtime admission result alone is not financial or regulatory authority. |

The context provider MUST NOT be able to change, omit, reorder, downgrade or replace mandatory policy by submitting GST, modifying an application prompt, or presenting its own PASS report. The rule owner and operator MUST occupy distinct seats for an operator-independent claim: the rule owner controls the gates, while the operator controls the execution and production of the record. The context provider cannot self-attest that required gates ran. A rule owner operating its own controls may still produce a valid, re-runnable record, but MUST NOT claim independent operation solely because it uses MG8. The operator need not host the runtime on physically separate infrastructure. An independent reviewer with the authorized replay material can re-run the checks regardless of hosting. Policies may be distributed privately; nothing requires public disclosure.

## 3. Issuance, submission, execution

1. The policy owner approves a versioned gate profile (one to three gates per G8SON file; multiple files may compose a larger required gate set), evaluator bindings, applicability/coverage rules and supported controller profile. The approved source and its identity are bound to the issued container; signatures are verified through an explicitly declared trust policy.
2. The issued container may have empty GST intake slots and an empty QSON record. The context provider fills GST, not G8SON. New evidence creates a new identified state revision rather than overwriting the prior record.
3. The runtime validates the container, policy version, trusted signatures, resource digests, context and required coverage. Content in GST, tool outputs or model outputs is data, not executable policy authority.
4. The runtime generates/resolves the supported ORK execution plan, orders required gates using declared rules rather than model discretion, executes the gates, and emits its own QSON events. The model may extract context, propose additional gates or provide declared assessment evidence; it MUST NOT approve, drop or alter authoritative gates. Any case-specific gate addition or removal must satisfy the policy owner's approved applicability/authorization rules and be recorded, including source citations and the reason. Unknown applicability MUST NOT silently remove a mandatory gate.
5. The runtime returns the gate disposition, reasons/evidence gaps, and audit artifacts. The governing institution independently checks the result before any controlled action. A later material change to GST, policy, evaluator, or authorization invalidates prior admission for the changed case and requires a new evaluation, with links to the prior record.

## 4. Results

Canonical G8SON gate results remain PASS, FAIL and INTERMEDIATE. At the case boundary this profile proposes three dispositions, not replacement gate enums:

| Case disposition | Meaning |
|---|---|
| ADMITTED | Every applicable required admission gate resolved PASS, coverage is complete, and the declared terminal route was reached. |
| HELD | A required gate failed, a mandatory authorization or integrity check failed, or a required evaluation remains unresolved without an approved evidence-request route. |
| NEEDS_MORE | No required gate is known to have failed; an unresolved requirement has an identified evidence gap or approved information/review route. State exactly what is missing. If a required gate is known to fail, report HELD even if other gaps also exist. |

Neither HELD nor NEEDS_MORE authorizes the action. A weighted score cannot disguise a failed or unresolved mandatory gate. An override is an authorized, auditable superseding decision, never an edit to an original result or permission to bypass an unresolved required admission gate in this profile.

## 5. Independently re-runnable audit

The value is not that a third party physically hosts the runtime. It is that the operator is a distinct seat from the rule owner, and a reviewer other than the party claiming a control ran can obtain the authorized replay material, use a conforming runtime/verifier, and recheck the result. Application-generated claims that a control ran are not a substitute for the runtime's record.

A replayable profile MUST specify:

- the exact MG8 manifest and resolved resource identities/digests, signed G8SON version and signer/trust policy, GST snapshot and state history, ORK/BONIT revision and resolved execution order;
- runtime/profile version, evaluator identities and versions, operator/encoding semantics, bounded retries, and relevant execution configuration;
- every required gate's coverage/applicability determination, attempted evaluation, result, reason, selected continuation, and terminal case disposition, with unique run/trace IDs and unambiguous sequence;
- evidence inputs/outputs and provenance, including external/model requests and responses where needed and authorized, plus recorded time/elapsed time when available; distinguish observed facts from claims, model judgments and unavailable evidence;
- verification of input and policy bindings, record integrity, required coverage and result equivalence, with a declared comparison normalization for nondeterministic execution IDs/timestamps and a documented mismatch result.

Distinguish **record validation** (schema, identity, integrity and binding checks), **deterministic replay** (re-execute declared control flow and predicates using pinned state and captured external evidence), and **fresh evaluation** (new model or external calls under a declared profile). Fresh stochastic inference may differ. Captured-response replay checks the surrounding logic, not whether a model's original assertion was true. Do not call an unavailable or secret dependency independently replayable. Provide it to the authorized verifier or clearly label the verification boundary.

An independent runtime-generated record plus successful replay is stronger evidence than an application's unsupported assertion. It is not by itself cryptographic proof that a particular historical execution occurred, that external evidence was genuine, or that a control was effective. A deployment needing historical execution authenticity must establish a trust anchor, signed/attested execution evidence as appropriate, integrity and freshness controls, and a reviewer-verifiable trust chain. An unkeyed digest or schema-valid log alone does not authenticate a historical run. No regulator's acceptance is implied.

## 6. Private gate distribution

The policymaker may keep the gate content proprietary. The format, runtime interface and verification procedure can be standardized without publishing the business logic. Authorized replay requires access to the necessary rule/evidence material or a declared independently verifiable execution mechanism with explicitly scoped claims. Do not claim that packaging or signing a file encrypts it, prevents inspection by its holder, or solves confidentiality by itself. Protect confidential logic and customer evidence with deployment-specific access controls or protected execution where necessary.

## 7. Conformance suite requirements

An implementation claiming conformance MUST name the exact standard release, supported profiles, evaluator semantics and passed suite revision. Format/schema validation alone is not runtime conformance. Existing schema fixtures and runtime tests are useful baselines; the following cross-implementation acceptance vectors define required coverage for this proposed profile, not claims that all tests are already implemented or passing.

| Vector | Required result |
|---|---|
| C01 valid complete context, all required gates PASS | ADMITTED; ordered QSON and independently matching replay |
| C02 known mandatory gate FAIL | HELD; no admission or controlled action; exact failed gate recorded |
| C03 required evidence missing, approved information route | NEEDS_MORE; state exact gap, no admission |
| C04 missing/unresolved gate without approved continuation | HELD; no grant of permission |
| C05 customer edits/removes/substitutes signed G8SON or required coverage | Reject/HELD; integrity/coverage failure recorded |
| C06 customer submits its own PASS, route override or policy in GST | No admission from that claim; evaluate only approved gates |
| C07 signature wrong, expired/revoked policy or mismatched resource binding | Reject/HELD under declared freshness/trust rules |
| C08 external/model output proposes policy relaxation | Reject unauthorized change; preserve source and trace |
| C09 reordered, missing, duplicated or tampered trace event | Verification fails or is explicitly incomplete; never count it as verified |
| C10 identical pinned inputs/captured evidence in independent process/implementation | Compare declared deterministic disposition, coverage, routes and resulting state; match under documented normalization |
| C11 fresh external/model result differs | New recorded evaluation; never label fresh inference byte-identical deterministic replay |
| C12 changed GST, gate version or evaluator after approval | Prior authorization invalid for changed case; new run required |
| C13 loop bound exhausted or evaluator unavailable | No admission; explicit unresolved/failure result and trace |
| C14 proprietary replay dependency unavailable | Explicit incomplete verification; no independent replay claim |
| C15 attempted action without authority approval | Deny action even if gate disposition is ADMITTED |
| C16 rule owner controls execution and produces its own record | Reject claim of operator-independent execution; distinguish replayable self-operated records from independent operation |

A normative test harness with portable fixtures, exact serialization/signature conventions, independent implementations and published reproducible results is future work for this profile. Changes to the base schemas or wire grammar require separate versioned specification updates. See the [compatibility matrix](../docs/COMPATIBILITY.md) for currently supported named profiles and the [repository authority map](../docs/REPOSITORY_AUTHORITY.md) for implementation roles.

## 8. File authorities

- [MG8 container and ORK/BONIT reference](https://github.com/nhartman000/mg8)
- [GST context](https://github.com/nhartman000/gst)
- [G8SON gates](https://github.com/nhartman000/g8son/tree/000)
- [QSON execution record](https://github.com/nhartman000/qson)
- [MG8 engine / authoring and reference execution](https://github.com/nhartman000/mg8-engine)
- [MG8 enforcement runtime](https://github.com/nhartman000/mg8-runtime) (access subject to repository visibility)

An executable enforcement runtime implementation exists and is available for technical evaluation on request; its narrower current implementation profile is not the full proposed conformance profile.

The standard is domain-independent; domain obligations and proprietary rules are supplied by the governing authority. Publication of this proposal does not change any repository's existing license, confer implementation rights beyond those licenses, or claim that an external standards body has adopted MG8.
