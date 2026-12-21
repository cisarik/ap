# ADR-0027: Trace Persistence and Bounded Git Authority

Status: Implementation candidate

Date: 2026-12-21

Artifact relationship: **historical** design rationale; retained evidence for
AP maintainers and consumers, discoverable through the ADR index.
[AP.md](../../AP.md) remains the sole semantic owner and
[PROMPT_CONTRACTS.md](../../PROMPT_CONTRACTS.md) owns exact structural
spellings. Retain this decision with its implementation history; retirement
requires separate explicit lifecycle authority.

## Context

Cross-project defect evidence measured against AP
`d7023cf037f6d17885c3ede5c04812c61640da50` recorded two gaps, D-22 and D-23:

- the direct-write default covered only the assigned Worker's report, so an
  Orchestrator's own prompts, notes, handouts, and evidence were shown in chat
  or declared downloadable and then carried into the trace by the Cooperator;
- no lane assigned the trace repository's Git work. Completed pairs stayed
  unarchived or were committed by the Cooperator, a long-lived trace checkout
  could fall behind its public branch without an authorized synchronization
  route, and a Worker authorized to stage project paths still needed a human
  commit.

AP already provided exact, separately authorized persistence and Git authority
(RF-19, RF-12, §5, §9), the three mutation axes, the direct-write report
default, atomic first-add pairing, and the combined implementation envelope
that may include a commit and a normal non-force push. What was missing was a
default for Orchestrator-authored artifacts, a trace Git executor with an
exact conditional grant, separation between trace and project Git permission,
a receipt outside the paired report, and a bounded Worker archival exception.
The earlier design rejected unbounded Worker archival because it would
conflate writing, reconciliation, and Git; the exception below is bounded to
one mechanical transaction.

The Cooperator approved the design and one local implementation candidate.
That approval is not independent acceptance, publication, consumer adoption,
or logical-whole closure.

## Decision

1. **Direct persistence of Orchestrator-authored artifacts.** On an activated
   trace, a capable Orchestrator with an exact positive path grant normally
   persists directly the artifacts it authors: exact issued prompts,
   append-once notes and revalidation records, handouts, and the
   reconciliation, acceptance, closure, and disposition evidence it authors.
   Each write requires physical containment, existing or separately authorized
   parents, collision and ownership checks, public-safe content, predecessor
   checks, and exact readback. A handout keeps its actual authorized author as
   default persister; the assigned Worker keeps the report default. Relay is
   used only for a recorded missing capability or explicit Cooperator
   selection. Stage 1 restoration stays read-only, and an opening write is a
   separately authorized routing action.
2. **Trace Git executor and conditional grant.** The Orchestrator coordinates
   archival. A capable direct Orchestrator is the preferred executor; the
   Cooperator may retain execution or serve as the named fallback; in
   ChatOrchestrator workflows the Cooperator owns trace Git actions unless it
   explicitly delegates one transaction to a capable Worker with access to the
   designated trace checkout. An inspection clone is never the trace working
   copy. Before a Git-backed exchange is issued, a capable executor and an
   exact conditional trace Git grant must exist; the grant becomes effective
   for archival only after the outcome is verified. Otherwise issuance is held
   or a permitted non-Git route is selected explicitly. An inactive trace
   requires no archival route.
3. **One repository per Git grant.** Each trace Git grant binds its
   repository, root, origins, executor, visibility, branch and destination
   ref, starting commit, expected parent, exact paths, subject, permitted
   operations, and verification. A synchronization before preparation is a
   separately granted fetch and exact fast-forward. The archival transaction
   stages literal paths, inspects the complete staged set, creates one ordinary
   commit in which both previously absent paths share a unique first-add
   commit, pushes only when separately granted after direct ref comparison and
   inspection of every newly reachable commit, and verifies ref and content
   directly. Neither a trace nor a project grant confers rights over the other
   repository. Force, history rewriting, broad staging, configuration or
   credential changes, and standing permission are excluded.
4. **Separate receipt and failure recovery.** The archival outcome is reported
   in a receipt outside the paired report. A failure preserves the frozen
   report, the first causal failure, and any existing commit. A missing
   receipt after an existing commit is recovered by verifying that commit;
   nobody recommits, rewrites the report, or substitutes an interruption.
5. **Bounded Worker archival exception.** A separately authorized capable
   Worker outside planning and independent review may archive its own
   completed pair when its client separates saving from terminal submission.
   It freezes and fully verifies the report first, performs the bounded
   transaction before terminal notice while its authority is live, and returns
   the separate receipt. The exception is unavailable after a prerequisite
   stop, under uncertain write capability, when saving is terminal submission,
   or when archival determines the task verdict. The report never contains its
   own archival commit identifier.
6. **Project Git inside one slice.** One preapproved implementation slice may
   name exact local staging, one commit with subject and expected parent, and,
   only when the grant separately specifies the destination and approves the
   publication boundary, a normal non-force push. Withheld publication leaves a
   verified local candidate; stage-only and read-only grants remain valid. The
   highest applicable evidence tier, E3 independent acceptance, E4 stage
   separation, stricter profiles, separate AP publication, and separate
   consumer pin decisions are unchanged.
7. **Contracts.** The three mutation axes, P1–P5, `Archival: wait-for-report`
   and `allow-now`, and the first-add evidence are retained. The delivery
   record gains three activated rows: `Persistence basis`, `Trace Git
   authority` (a separate grant reference conveys no permission to its
   reader), and `Trace Git receipt`. The four prompt satisfiability
   comparisons are extended to executors, repositories, archival routes, and
   cross-repository substitution.

## Semantic Ownership and Projections

- `AP.md` owns the meaning: RF-02, RF-03, RF-12, RF-19 (direct persistence,
  trace Git authority, Worker archival exception), §5 mutation axes and the
  project Git grant, §7 prompt satisfiability check, §9 one-repository grants,
  §13 notes, §14 handouts and Stage 1, §15 withheld publication, §18 stop, and
  §19 anti-patterns. Every new normative rule names an artifact-detectable
  surface. Actual reading and initial native-mode behavior remain
  behavioral-normative in their existing owners.
- `PROMPT_CONTRACTS.md` owns the spellings: report core item 7, the activated
  annex table, the Mutation Axes Record, Common Worker Task Fields pointers,
  the External Trace Activation Record, the Standard Markdown/Git Exchange
  Projection, the three activated delivery rows, the source-read-only delivery
  example, the blocked-report example, the combined envelope fields, the Fresh
  Implementation Worker output, and the AP Integration Task.
- `AP_ORCHESTRATOR.md`, `AP_WORKER.md`, `ARTIFACT_LIFECYCLE.md`,
  `INTEGRATION.md`, and `UPDATING.md` are operational projections that point
  to those owners.
- `README.md`, `FAQ.md`, `GLOSSARY.md`, and `INTUITION.md` are explanatory
  projections.
- This ADR and `CHANGELOG.md` are historical projections.

`PROMPT_ENGINEERING_PATTERNS.md`, `INFOSEC.md`, the executable `ap`,
`ap.project.conf`, the managed `AGENTS.md` block, schema v1, and consumer
repositories are unchanged.

## Rejected Alternatives

- **Making the Cooperator the default persister or trace Git actor**: rejected
  because it turns the human owner into a file and Git courier for artifacts
  other participants author; the Cooperator remains the named fallback.
- **Unbounded Worker self-archival**: rejected, consistent with ADR-0023,
  because it conflates writing, reconciliation, and Git; only the bounded
  transaction above is permitted.
- **A single Git grant covering project and trace repositories**: rejected
  because the two repositories carry different publication decisions.
- **A fourth mutation axis, a new role, phase, or variant**: rejected; the
  existing axes and delivery record express the scope.
- **A `Trace Git publication owner` field, an attestation register, or a
  mechanical validator**: rejected; the existing `Git publication owner` names
  the executor and the satisfiability check remains a review.
- **Archiving the prompt before the outcome, or writing a commit identifier
  into its own report**: rejected because both create a self-reference; the
  receipt stays outside the report.
- **Automatic trace synchronization or recovery**: rejected; fetch and
  fast-forward need their own grant and classification under RF-12.

## Partial Supersession

- ADR-0022 recorded that the Worker is strictly prohibited from self-archiving.
  This ADR retains that default and adds one prospective, separately granted
  exception outside planning and independent review.
- ADR-0023 decisions 6 and 7 and ADR-0026 decision 5 established separate
  authorship, persistence, reconciliation, and Git ownership with a
  direct-write default for the Worker's report. This ADR adds the Orchestrator
  default for its own artifacts and names trace Git executors; those decisions
  are otherwise retained.
- The RF-19 sentence that assigned trace Git actions to the Cooperator in
  ChatOrchestrator workflows now applies unless the Cooperator explicitly
  delegates one transaction to a capable Worker. Trace implementation
  documentation that repeats the earlier sentence keeps its meaning under its
  own pin and is updated separately.

The bodies of ADR-0022, ADR-0023, ADR-0026, and every other historical ADR are
unchanged.

## Compatibility and Migration

The change is prospective. Historical prompts, reports, handouts, receipts,
and filenames keep their meaning under their governing AP pin. The three
mutation axes, the standard report header, terminal statuses, coordinates,
the unsuffixed exchange-`01` grammar, the executable `ap`, the managed
`AGENTS.md` block, schema v1, and the project contract are unchanged, so
consumer `doctor` compatibility is unaffected. The new delivery rows are
activated only when named; a grant issued before adoption needs none of them.
Consumers adopt only through an explicit pin update, with any consumer file
that pins the AP commit moved in the same pin change.

## Consequences

A capable Orchestrator saves its own trace artifacts without a courier step,
a completed pair has a named executor before it is needed, and a Worker can
finish a preapproved project slice through one local commit. Every Git-backed
exchange now requires the Orchestrator to secure an executor and a conditional
grant at issuance, and every archival produces a separate receipt. Practical
improvement in manual file transfers, human Git interventions, and failed
archival attempts remains unmeasured until observed in later wholes.

## Validation

Documentation-first proportional validation under ADR-0015 applies: exact
changed-path and mode checks, historical-byte preservation, Git whitespace
checks, link, anchor and heading checks, spelling and neutrality checks,
single-owner review, and a paper walk-through of the frozen plan's sixteen
control cases plus interruption after commit before receipt and an unapproved
ancestor under a trace-only tip. Because the sole normative protocol changes
authority across repositories, the evidence tier is E3 and fresh independent
acceptance of the exact candidate is required; the implementer's review does
not supply it.

## Rollback

Before publication, the candidate is simply not published; discarding a local
commit needs its own grant. After publication, rollback is an ordinary revert
commit under a separate grant, never a force push. A consumer that adopted the
pin rolls back through its own explicit pin task. A trace pair archived under
the exception remains valid historical evidence.

## Related Documents

- [Direct persistence of trace artifacts](../../AP.md#direct-persistence-of-trace-artifacts)
- [Trace Git authority](../../AP.md#trace-git-authority)
- [Worker archival exception](../../AP.md#worker-archival-exception)
- [Prompt satisfiability check](../../AP.md#prompt-satisfiability-check)
- [Mutation axes](../../AP.md#mutation-axes)
- [Cooperator Delivery and Trace Destination Record](../../PROMPT_CONTRACTS.md#cooperator-delivery-and-trace-destination-record)
- [ADR-0022](0022-default-agent-dispatch-trace-integrity-and-pin-presentation.md)
- [ADR-0023](0023-practical-workflow-consolidation.md)
- [ADR-0026](0026-run-scoped-orchestration-mutation-axes-and-direct-write-reports.md)
- [ADR-0015](0015-monolithic-ap-test-suite-retirement.md)
