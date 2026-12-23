---
interview-policy: always
type: decision
number: "0013"
title: "Measure human-AI work economics through a bounded TraceYield pilot"

agency: "DecoupledLogic"
client: "DecoupledLogic"
project: "traceyield"
product: ~
service: ~
workItem: ~

status: Drafted
framing: short-circuited
supersededBy: ~
standardsChanged: ~
statusHistory:
  - status: Drafted
    date: 2026-12-23
    user: agent-charles
    note: "Promoted from intake Q280; bounded pilot proposed, not accepted for delivery."

createdAt: 2026-12-23
updatedAt: 2026-12-23
removedAt: ~

author: agent-charles
owner: Charles
agent: agent-charles

strategicAlignment: 5
agencyValue: 4
clientValue: 3
userValue: 5
urgency: 3
viability: 4
feasibility: 4
deadlineWeight: 2
complexityPenalty: 2
sas: 3.80
---

# Decision 0013: Measure human-AI work economics through a bounded TraceYield pilot

## Status

Drafted. Worth investigating through a bounded pilot; operator acceptance of this decision and planning are separate gates.

## Problem

TraceYield measures LLM interaction cost and efficacy, but does not establish the human effort, total actual cost, verified output or realized value of combined human-AI work. The operator needs evidence of the economics of work across AI products without manually logging every activity. Prompt timestamps and session spans are available, but elapsed time is not a reliable measurement of active human effort or AI execution.

On the reviewed main commit 34e3a22, TraceYield has Claude Code and Codex transcript adapters, neutral records, a canonical usage store, aggregation, and read-only run extraction. Claude's wall_ms represents a gap between assistant records. Consumer chat exports offer conversation evidence but do not reliably establish model runtime, tokens or per-message billing. Missing data must remain unknown.

This request concerns the operator's local personal work analysis, not employee surveillance or a replacement for the agency's existing operational capture. Tempo Decision 0100 is accepted: Tempo owns its model-call capture and stage instrumentation, sends usage to Revi's store, and owns its pricing rule independently of TraceYield. This decision does not amend that architecture. A future cross-system join requires an explicit compatible contract and authorization.

The framing gate was evaluated against the rich intake source: problem, desired outcome, alternatives, constraints and a bounded experiment were present. No additional interview was necessary for the pilot decision; design questions such as platform permissions and attribution accuracy remain open.

## Options Considered

### Option A (chosen): Extend TraceYield with a local, evidence-first pilot

Reuse existing transcript extraction and evaluate consumer chat exports as observations. Reconstruct selected sessions, distinguish observed from inferred effort, and calculate a transparent work-cost estimate with explicit gaps. Use a small operator-reviewed sample to assess utility and error before designing additional collectors.

- **Pros:** Tests the central measurement problem cheaply; reuses existing provider and reporting foundations; avoids duplicating existing telemetry contracts.
- **Cons:** Historical sources lack complete timing and work-item identity; some manual confirmation will remain; actual value cannot be inferred from activity alone.

### Option B: Build a real-time cross-platform collector first

Implement browser, desktop and mobile collectors plus synchronization and a unified event store up front.

- **Pros:** May capture finer-grained interaction and application activity.
- **Cons:** Platform restrictions, permissions, maintenance, data retention and cross-device correlation are substantial; more events do not prove better measurement of human work.
- **Why not:** Cost and complexity are premature until the evidence model and reconstruction quality are demonstrated.

### Option C: Retain existing AI-only analytics and manually log human time

- **Pros:** No architectural change; supports current token and tool analysis.
- **Cons:** Leaves the stated manual time-logging problem and missing outcome economics unresolved.
- **Why not:** Does not test the desired outcome.

## Decision

Propose a local TraceYield pilot to measure cost and effort per verified outcome, starting with existing coding-agent transcript evidence and authorized consumer chat exports. Do not build a new work store, centralized multi-device service or real-time device collector in the first slice.

1. Preserve source observations separately from derived intervals and activity labels. Record source, actor, identifiers where available, timestamps, interval semantics, provenance, confidence and unknowns. Do not assign fabricated durations or turn missing token counts into zero usage.
2. Distinguish human interaction or inferred effort, model response latency, observed agent/tool execution, wait and elapsed time. Union overlapping human intervals; preserve concurrent agent durations separately. Classify discovery, decision-making, implementation, review and verification where supported; keep unclassified work visible.
3. Calculate actual human labor and actual AI subscription/API expenditure separately from API-equivalent list-rate cost; use a documented subscription allocation policy. No double charging or inferred billable hours. Estimate comparable non-AI baseline and realized value only with evidence and explicit uncertainty. Use accepted-outcome evidence instead of counting messages as productivity.
4. Use a manually associated stable work-item identity for the initial sample. Preserve Tempo Decision 0100's capture, storage, pricing and ownership boundaries. Any later data contract must reconcile existing Q44/Q238 and Tempo Decision 0100 rather than introduce a parallel execution or accounting authority.
5. Retain local-first structural capture and explicit consent for content. No keylogging, clipboard collection, screenshots, credentials, unrelated app activity, location tracking or publication of personal usage or employment records.
6. Evaluate the pilot against a small, operator-reviewed sample, including pauses, overlapping runs, multiple devices or duplicate observation sources, missing timestamps and unrelated conversations. Report observed/inferred/unknown intervals, discrepancies and reconciliation effort. The design stage must define sample size, acceptable error and cost-coverage thresholds. Continue to browser, Android, macOS or other instrumentation only where the pilot establishes a meaningful evidence gap and a proportionate collection method.

Reconcile existing TraceYield request deduplication and model-version pricing work (Decisions 0011 and 0012) before relying on list-rate estimates. A proposed historical pilot can report actual subscription expenditure without waiting on token cost corrections. Do not claim a profitability result when revenue, attribution or acceptance evidence is unavailable.

## Consequences

### Positive

- Human-AI work economics becomes testable without requiring a new platform or daily manual timesheet.
- Confidence and provenance are visible, and historical sessions can inform the next instrumentation decision.
- Existing run analysis, canonical usage and cost accuracy work remain useful.

### Negative

- Historical exports cannot prove active attention or internal computing time; some intervals will remain unclassified.
- Accurate attribution and economic outcome evidence may require small amounts of operator reconciliation and external records.
- Future real-time collectors may be justified but no cost or accuracy improvement is guaranteed.

### Neutral

- The pilot does not change the existing TraceYield daily report, Tempo live capture or Revi usage store contracts.
- The broader five-rung improvement framework remains useful, with measured value rather than volume as the goal.

## Standards Impact

None. The proposal conforms to the existing work and evidence ownership boundaries; it neither defines nor amends a model standard. A later integration contract or change to accepted Tempo Decision 0100 would require its own reviewed decision.

## Implementation Notes

The first experiment should establish a reproducible sample of coding-agent and consumer chat activity, an interval and attribution model, and an evidence-qualified cost comparison for accepted work. Existing source parsers, run extraction, schema-drift handling and privacy policies should be assessed for reuse. Consumer exports can be manually supplied; do not assume undocumented account APIs. Official sources include [ChatGPT export](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data), [Claude export](https://support.claude.com/en/articles/9450526-export-your-claude-data) and [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage).

Deferred options include browser response and visibility events, Android authorized app usage, macOS application activation, iOS restricted activity APIs and supported runtime telemetry. The pilot must demonstrate that a specific missing signal warrants a collector before any device rollout. A cross-device data store, centralized employee measurement, automated billing and automated outcome valuation are out of scope.

SAS assumptions: very high strategic alignment and operator value (5 each), agency reuse likely (4), client value indirect and unvalidated (3), recurring but not deadline-driven need (urgency 3, deadline weight 2), likely useful and feasible for the bounded sample (4 each), moderate-low complexity for the pilot only (2). These scores are provisional agent judgment, not a measured business case or a score for the entire cross-platform vision.

## Traceability

| Stage | Document | Status |
|-------|----------|--------|
| Request | Q280, portfolio intake | Promoted at triage |
| Decision | This document | Drafted |
| Plan | Not started | - |
| Guide | N/A | - |

## Related Decisions

- [0001: Aggregate flip](0001-aggregate-flip.md)
- [0002: As-billed costing](0002-as-billed-costing-per-activity-date-pricing.md)
- [0004: Raw event retention](0004-raw-event-retention-archive-before-null.md)
- [0010: Run extraction](0010-run-extraction-json-from-provider-logs.md)
- [0011: Count each Claude model request once](0011-count-each-claude-model-request-once.md)
- [0012: Price by model version](0012-price-by-model-version-per-model-rate-cards.md)
- Tempo Decision 0100: Measured time and tokens per stage, turn and work item; preserve its accepted ownership and capture rules.
- Portfolio Q44, Q238 and Q266-Q269: related integration, usage ingestion and cost accuracy requests; do not duplicate or silently supersede them.

---

**Decision makers:** Operator and product owner
