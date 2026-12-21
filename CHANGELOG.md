# Changelog

Artifact relationship: **historical delivery record**. This file records
human-readable AP distribution changes; it is not a current semantic owner or
task authority. Git history remains the exact content archive, and `AP.md`
remains the sole live normative protocol.

## Unreleased

- Added direct persistence of Orchestrator-authored trace artifacts, a trace
  Git authority lane with a separate receipt, a bounded Worker archival
  exception, and an optional project push inside one implementation grant
  under [ADR-0027](docs/adr/0027-trace-persistence-and-bounded-git-authority.md):
  on an activated trace a capable, permitted Orchestrator persists its own
  prompts, append-once notes, handouts, and authored evidence; a Git-backed
  exchange requires a capable executor with an exact conditional trace Git
  grant before issuance; a trace grant and a project grant each bind one
  repository and never transfer; the delivery record gains the activated rows
  `Persistence basis`, `Trace Git authority`, and `Trace Git receipt`; and
  the four prompt satisfiability comparisons cover Git executors,
  repositories, and archival routes. The standard report header, three
  coordinates, three mutation axes, executable, managed block, schema v1,
  consumer pins, and historical ADR bodies are unchanged. This entry records a
  local implementation candidate; independent acceptance, publication,
  consumer adoption, and logical-whole closure remain separate evidence.

- Added run-scoped orchestration and direct-write report persistence under
  [ADR-0026](docs/adr/0026-run-scoped-orchestration-mutation-axes-and-direct-write-reports.md):
  an Orchestrator session scope (`logical-whole | development-run`,
  explanatorily the Master Orchestrator) that adds no role or authority; run
  maps, provisional handouts and per-whole handout revalidation; three mutation
  axes with read-only scoped per axis; a direct-write default for a capable
  Worker's own trace report; a four-comparison prompt satisfiability check;
  consumed coordinates after a blocked exchange; and a consumer-neutral
  standing upgrade-ledger maintenance duty. The executable, managed block,
  schema v1 and historical ADR bodies are unchanged. Independent candidate
  acceptance, publication, consumer adoption and closure remain separate
  evidence.

- Added ChatOrchestrator offline Git-bundle transport under
  [ADR-0025](docs/adr/0025-chatorchestrator-offline-bundle-transport.md):
  executable `ap bundle` from a standalone AP checkout; exact committed bundle
  evidence distinct from independently observed current public branch evidence;
  cumulative incremental packages; explicit companion-trace opt-in; and a
  first-Planner delivery correction for full Orchestrators with authorized
  dispatch. Native planning mode for the first Planner is unchanged. Historical
  ADR bodies, schema v1, managed block, and existing `init`/`doctor`/`project`/`exec`/`update`
  contracts are unchanged. Independent candidate acceptance, publication,
  consumer adoption and logical-whole closure remain separate evidence.

- Implemented the approved documentation design in
  [ADR-0024](docs/adr/0024-reliable-execution-and-cooperator-experience.md):
  coherent action/prerequisite/output authority, exact expectations bound to
  their objects and sources, and explicit stop/residual-check/finishing scope.
  Reorganized the existing common task catalog and added complete source-review
  delivery and blocked-report examples, with consolidated role/lifecycle
  guidance for source gaps, owner sessions and separate evidence states.
  Existing field spellings, executable, schema, runtime, managed block and
  consumer pins are unchanged. Independent candidate acceptance, practical
  finishing rehearsal and publication remain separate evidence.

- Consolidated practical AP workflow under the accepted design in
  [ADR-0023](docs/adr/0023-practical-workflow-consolidation.md): Orchestrator /
  ChatOrchestrator access profiles; initial manual native Planner and preserved
  subsequent delivery; bounded additional planning; visible routing capsules;
  exact separately authorized prompt/report persistence and completion; truthful
  handout authorship/continuity; compact Worker reading; causal validation;
  functional specialists; MEASURED/LEAD critique; and contextual continuation.
  Explicit RF anchors preserve the canonical links already used by the projections.
  Meta retains its own zero-based filename suffix and handoff/closure sequence.
  This prospectively supersedes the affected choices in the earlier entries
  below, preserving their history. Standard report header, statuses, coordinates,
  executable, managed block, schema, runtime and consumer pins are unchanged.
  Design acceptance is separate from independent candidate acceptance,
  publication and closure.

- Established default agent dispatch for Agent Orchestrators with a lawful P14
  Cooperator model opt-out exception; added the trace companion integrity
  invariant (rejecting prompt duplicates as report companions) and direct
  Orchestrator trace archival upon dispatch return without imposing courier or
  archivist labor on the Cooperator; added the Orchestrator initialization
  signal requirement in restoration handouts and rotation prompts (with the
  trace filename convention `00_handout_agent.md` vs `00_handout_readonly.md`);
  and added an explicit pin-time presentation and envelope review hook in
  `UPDATING.md` with an illustrative project-owned presentation capsule in
  `INTEGRATION.md`. `AP.md` remains the sole semantic owner. No 4th role, no emoji-as-AP-field, no mechanical
  doctor validators, and no consumer managed-block changes. Recorded by
  [ADR-0022](docs/adr/0022-default-agent-dispatch-trace-integrity-and-pin-presentation.md).
  Existing consumer pins retain their original meaning; consumer adoption and
  logical-whole closure remain separate.
- Added a per-role minimum-reading spine owned in `AP.md`; defined three
  rule-detectability classes (artifact-detectable, behavioral-normative,
  undetectable-and-unenforced) with a detection-surface requirement for newly
  added normative rules; converted cross-surface restatements of owned rules
  to pointers with one orientation sentence (planning budget, freshness versus
  independence, closure signal, omitted permission, and further inventoried
  instances); formalized the AP-run per-whole Orchestrator notes convention
  (`00_notes.md` — local grammar, never a universal field) in the Orchestrator
  handbook and the artifact lifecycle projection; and defined
  adopted-and-testable criteria for consumer pin adoption. `AP.md` remains the
  sole semantic owner. No new RF family, field, record, executable `ap`,
  schema, managed-block, Meta, or FrameNest mutation, and no mechanical
  validation. Recorded by
  [ADR-0021](docs/adr/0021-followable-spine-and-restatement-conversion.md).
  Existing consumer pins retain their original meaning; consumer adoption and
  logical-whole closure remain separate.
- Clarified existing RF-02, RF-05, and RF-06 semantics and their projections
  so that an Orchestrator capability profile (Agent or Read-Only) remains a
  descriptive label of one ORCHESTRATOR role rather than a fourth persistent
  role, dispatch delivers one complete authoritative Worker prompt into one
  concrete ordinary Worker session under whole-or-route authorization, a
  parent-context or inherited-reasoning session is not a fresh session and
  cannot provide independent acceptance, and Orchestrator-direct action stays
  inside a bounded intuition boundary that never replaces Worker authority or
  required independent acceptance. Added the brief optional `INTUITION.md`
  explanatory projection with advisory quick-rules, a `README.md` reading
  pointer, an `ARTIFACT_LIFECYCLE.md` distribution row, three `GLOSSARY.md`
  definitions, an operational `AP_ORCHESTRATOR.md` section with one
  decision-table row, Worker-side stop-and-report sentences, clarifying
  sentences at the existing delegation routing fields, and advisory pattern
  P19. `AP.md` remains the sole semantic owner. No new rule family, field,
  record, executable `ap` change, schema, managed-block, Meta, or FrameNest
  mutation, and no mechanical prompt or independence validation. Recorded by
  [ADR-0019](docs/adr/0019-subagent-delivery-of-worker-sessions-and-orchestrator-capability-profiles.md)
  and
  [ADR-0020](docs/adr/0020-intuitive-mode-orchestrator-boundary-and-intuition-projection.md)
  as accepted historical rationale. Existing consumer pins retain their
  original meaning; consumer adoption and logical-whole closure remain
  separate.
- Clarified existing RF-06 and RF-16 semantics and their projections so that,
  when a consuming project has an applicable usable declared execution
  operation or project-owned capability gate, the Orchestrator resolves it
  before prompt issuance, the authoritative Worker prompt makes it the
  canonical execution or capability path, a silent equivalent-looking ambient
  parallel route is prohibited, and deviation is lawful only through explicit
  bounded task-specific authority. Ambient IDE, terminal, login-shell,
  inherited-environment, and retained-socket state is classified as
  convenience state, not authority or guaranteed capability. `AP.md` remains
  the sole semantic owner; existing Common Worker Task Fields carry the
  binding with no new record or field. No executable `ap`, schema,
  managed-block, Meta, or FrameNest mutation, and no mechanical prompt
  validation. Recorded by
  [ADR-0018](docs/adr/0018-consumer-declared-execution-route-binding.md) as
  accepted historical rationale. Existing consumer pins retain their original
  meaning; consumer adoption and logical-whole closure remain separate.
- Extended existing RF families so an Orchestrator can emit a compact,
  cost-proportional Worker grant plus a project-owned Cooperator delivery
  package: selected validation ladder, reasoning and repeated-gate stop,
  development-envelope activation by reference, and trace-destination
  projection. `AP.md` remains the sole semantic owner. New records default
  `not-used`. Presentation, envelope, and local-trace grammar stay
  project-owned. No executable `ap`, schema, managed-block, Meta, or FrameNest
  mutation. Recorded by
  [ADR-0017](docs/adr/0017-cooperator-ergonomics-cost-proportional-execution.md)
  as accepted historical rationale. Consumer adoption and logical-whole
  closure remain separate.
- Added the two-stage Continuation Bootstrap, optional explicitly declared
  consumer-owned Markdown storage for active RF-09 upgrade observations, and a
  bounded same-session report-rendering repair for a frozen planner artifact
  that lacks AP's separate terminal Worker report. Seeds, ledgers, artifacts,
  old grants, and repairs remain non-authorizing. Existing consumers remain
  unchanged until an explicit AP pin update and optional project-local ledger
  adoption; the managed block, CLI, schema v1, executable validation, tests,
  providers, deployments, and production are unchanged. Recorded by
  [ADR-0016](docs/adr/0016-universal-continuation-and-upgrade-ledger-storage.md).
- Retired the monolithic AP repository suite `tests/ap_tool_tests.sh` and removed
  live claims that it is current semantic enforcement. Protocol and
  documentation evolution now use documentation-first proportional validation:
  direct semantic review, ownership and projection review, exact diff and
  link/path inspection, bounded repository and Git evidence, independent review
  when risk warrants it, and practical AP use. Executable `ap`, schema v1,
  stable integration, the managed consumer block, consumer pins, and ordinary
  consumer/software testing evidence are unchanged. Recorded by ADR-0015.
- Added the prospective AP-native logical-whole, Worker-session, and exchange
  coordinates plus an optional subordinate external analytic-development trace,
  standard Markdown/Git exchange grammar, atomic after-outcome archival, and
  restoration precedence under
  [RF-19](AP.md#rf-19-external-analytic-trace-and-worker-exchange-identity).
  Historical prompts retain their original AP pins. CLI behavior, schema v1,
  the managed block, stable variant selection, and consumer pins are unchanged.
  The entry originally recorded a local implementation candidate; the unchanged
  decision was later independently accepted at corrected tip
  `81dee2c182322ac95999e5d4ee42072b6040e44a`, published at that exact tip, and
  ORCHESTRATOR logical-whole closure is recorded separately by the
  successor-handout closure record. Rationale is recorded by ADR-0014.
- Consolidated every durable AP rule family under a stable semantic-owner map
  in `AP.md`; classified subordinate artifacts as structural, operational,
  advisory, explanatory, historical, executable, or consumer projections;
  retained exact schema spellings in `PROMPT_CONTRACTS.md`; and added finite
  planning, correction, acceptance, phase-result, escalation, and
  ORCHESTRATOR-only closure relationships. Compressed role and newcomer
  projections with canonical links and relationship validators. This changes no
  `ap` runtime, schema-v1, stable variant tuple, managed block, consumer pin,
  provider, deployment, or production state. Recorded by ADR-0013.
- Made the test runner fail closed: one central content-scanner prerequisite,
  scan outcomes that separate a clean scan from a missing scanner, explicit
  usage and unknown-argument handling, and temporary-state cleanup on
  completion, interruption, and closed-pipe termination.
- Added Cooperator routing sovereignty, distinct recommended/selected/observed
  route provenance, narrow material-phase gates, fresh-boundary session
  defaults without plan-after-plan or audit-after-audit recursion, and the
  `upgrade <canonical-repository>` observation ledger with neutral `untriaged`,
  non-authorizing acceptance, exact task grants, and closure reconciliation.
- Added bounded provider-call accounting: no universal numerical ceiling,
  reason-bound caps, single-call-in-flight sequencing, nine separate accounting
  metrics with explicit relationships and observed, explained-unknown, and
  not-applicable states, the continuous closure loop, authorized in-cycle
  fixture preparation, and billable-side-effect awareness.
- Bounded owner-executed command transport, the owner-controlled `sudo`
  lifecycle scoped to the pending operation with evidence-bearing release
  states, and the authentication boundary separating socket permission,
  transport reachability, application identity, authoritative browser/CLI/API
  readback, and response parsing.
- Added the browser verification stall guard with stable episode identity,
  success after zero to two attempts, and conclusive early stop, plus the
  three-role Cooperator-decision, Orchestrator-issuance, Worker-validation
  amendment lifecycle that retires a superseded expectation without widening.
- Added multidimensional use of the five canonical recovery-candidate classes
  with exact units, deterministic primary-action precedence, preserved
  secondary provenance, complete pre-existing failure and evidence-probe
  classification, the Orchestrator-owned project-declared closure signal, and
  bounded correction routing that prevents audit-after-audit recursion.
  `Logical whole` is now the preferred term and `logical block` remains a
  compatible synonym.
- Added the protocol-variant selection boundary: exactly one governing source
  declared as one canonical repository identity, one immutable version identity,
  and one variant, with no silent mixing of rules across variants. The real
  init/doctor path resolves the existing canonical tuple as `stable`, so exact
  stable consumers need no managed-block migration.

- Added risk-routed orchestration and implementation planning, healthy
  same-session continuation, E0–E4 evidence tiers, report/audit/handoff and
  plan-cycle budgets, safe combined implementation envelopes with separate
  fresh independent acceptance, repeated-blocker escalation,
  failure-preserving automation and privilege rules, expanded communication and
  surface routing, and human-governed collaboration that preserves meaningful
  Cooperator decisions without deterministic-step microapproval; recorded by
  ADR-0011 with semantic scenario coverage.

- Added the advisory Community-Profile-style `INFOSEC.md` defensive-security
  specialization with a small normative Defensive-Security Task Anchor in
  `AP.md`, the machine-testable security finding and audit contract family in
  `PROMPT_CONTRACTS.md`, risk-weighted routing, containment and sensitive
  evidence rules, a dated source registry, ADR-0010, and stable semantic
  diagnostics with mutation-checked fixtures.
- Added provider-neutral Worker surface and model routing: Cooperator
  announcement, Orchestrator recommendation, and Worker observation rules,
  requested-versus-observed evidence classes, quota and independence
  discipline, lowest-sufficient reasoning, no silent fallback, refusal
  non-bypass, dated model-suitability evidence records, and stable routing
  diagnostics with mutation-checked fixtures.
- Added capability-aware four-state Worker routing, an explicit
  Plan-to-Execution authority transition, permission/containment/authority and
  side-effect separation, one-active topology with a bounded parallel exception,
  rotation/refusal/untrusted/sensitive-context security boundaries, the advisory
  source-grounded `PROMPT_ENGINEERING_PATTERNS.md` library, ADR-0009, and
  structural regression coverage.
- Consolidated the live protocol into one normative `AP.md`.
- Removed parallel live protocol-generation files from the working tree.
- Selected pinned `.ap/` Git submodule distribution for consuming projects.
- Added the dependency-free `ap` integration tool with `init`, `doctor`, and
  explicit update commands.
- Replaced copy-based adoption with a managed `AGENTS.md` integration block.
- Removed permanent source-session BOOT, NEXT, and WORKERS artifacts from the AP
  source distribution.
- Documented dynamic Orchestrator restoration prompts as the default rotation
  path.
- Kept repository handoff artifacts exceptional, Worker-authored, and
  lifecycle-bound.
- Added migration guidance for projects that previously copied AP files.
- Hardened update validation with strict pinned doctor checks, candidate
  validation for update and rollback review, forward-only update semantics, exact
  managed-block checks, and safer temporary publication.
- Formalized adaptive orchestration phases, separate preflight criteria,
  reasoning-effort recommendations, public-verification evidence tiers,
  browser and Cooperator acceptance boundaries, and optional Discovery Records.
- Tightened the adaptive lifecycle contract so every Worker prompt receives a
  reasoning recommendation, separate preflight supports Worker-executed and
  Orchestrator-led Cooperator-executed modes, restoration prompts are
  field-complete at rotation, Safari/WebKit evidence is labelled precisely, and
  Discovery Records cannot become sole authority for accepted decisions.
- Formalized Worker session profiles, Fresh Evidence Probe mutation boundaries,
  independent certification limits, bounded correction and re-audit sequencing,
  logical-block closure, restoration readiness, restoration continuity layers,
  and project-configurable communication routing.
- Added mandatory fresh/current Worker session targeting, explicit
  current-session authority renewal, terminal authority expiration for
  PASS/PARTIAL/BLOCKED and cancelled or superseded tasks, and target-linked
  independent certification boundaries.
- Made repository gates checkout-topology aware: detached pinned submodules pass
  at the exact containing-repository gitlink, standalone checkouts retain
  applicable active-branch and public-ref gates, and regression coverage
  protects detached-submodule doctor behavior.

## Historical Generations

Previous protocol generations and deleted source-session artifacts are available
through Git history by commit SHA. They are not retained as current files
because the live repository must expose one clear protocol and one integration
path.
