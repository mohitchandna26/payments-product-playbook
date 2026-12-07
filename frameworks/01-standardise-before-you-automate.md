# 01 · Standardise before you automate

> Automation built on messy data creates technical debt faster than it saves time.

## The problem

Merchant onboarding is slow. Everyone agrees it should be automated. Engineering builds integrations between the CRM, the contract tool, the ticketing system and the provisioning systems. Six months later:

- Integrations break whenever someone renames a field
- Teams still re-type data because they don't trust the upstream copy
- Each "automated" handoff needs someone to check it
- Time-to-live has barely moved

The root cause was never a missing integration. It was that **no one had agreed what a complete merchant record looks like**, or which system owns each piece of it.

## The principle

**Define the record, then connect it, then automate it.** Each layer has to deliver value on its own, so the programme is worth doing even if the later phases slip.

## The method

### Phase 1: Define the record (no engineering needed)

1. **Map the journey.** List every stage from first contact to the first live transaction, and the team that owns each one.
2. **Audit the data.** For every field a merchant record needs, record where it lives today, who enters it and how many times it gets re-entered. Expect 30–40 fields and a lot of surprises.
3. **Write the data dictionary.** For each field: definition, format, owning team and the **one** system of record. Get sign-off from compliance, legal, sales and operations.
4. **Fix the front door.** Redesign the intake form so it can't be submitted incomplete: conditional fields per merchant type, required documents and a pre-submission checklist. This is usually the biggest quick win, because rework loops cost days each.
5. **Set a baseline.** Instrument time-to-live, rework rate and re-entry touchpoints *before* you change anything else.

### Phase 2: Connect the data

1. Make stage transitions **system-triggered**: a status change notifies the next team and attaches a pre-filled handover pack.
2. Replace approvals in chat and email with **structured, gated sub-tasks** that have SLA timers.
3. Build a few **point-to-point integrations** at the highest-volume re-entry points, scoped against the Phase 1 data dictionary.

### Phase 3: Automate the final mile

1. Trigger provisioning automatically for **standard** merchants, reading from the system of record.
2. Send non-standard cases into an **exception workflow** instead of designing for the edge cases first.
3. Track the **straight-through rate**: the percentage of merchants who go live with zero manual re-entry.

## Metrics

| Metric | Why it matters |
|---|---|
| Time-to-live (by segment) | The outcome merchants feel; split standard from complex merchants |
| Rework rate | Percentage of cases needing an extra information round; shows intake quality |
| Re-entry touchpoints per merchant | A direct measure of waste |
| Idle time between stages | Shows where handoffs, not work, are the bottleneck |
| Straight-through rate | The long-term health metric for the whole system |

## Anti-patterns

- **Buying a new platform to fix a data problem.** Enrich the systems teams already use before adding another one.
- **Averaging every merchant together.** Complex merchants will always take longer. Segment the target, or the improvement disappears in the average.
- **"Everyone owns data quality."** Then no one does. Name an owner for every field.
- **Leaving measurement until later.** If you can't show the baseline, you can't prove the impact.
