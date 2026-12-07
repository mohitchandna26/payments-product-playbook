# 04 · Dispute & chargeback readiness

> You don't find out how ready you are for disputes when you launch. You find out when the first invoice arrives.

## The problem

Disputes are usually the last thing designed and the first thing that hurts. A payment method goes live and volumes grow. Then:

- The scheme sends dispute notices by email or in a monthly file, weeks after the fact
- No one internally is alerted, so response windows are missed
- A cluster of fraud from one merchant or PSP shows up only as a large, unexpected bill
- Nobody is sure who carries the liability: you, the PSP or the merchant

By then the money is gone, and the conversation turns to blame instead of recovery.

## The principle

**Treat disputes as a product flow, not an ops exception.** Every payment method needs a defined path from *dispute raised* to *money recovered or written off*, with an owner and a clock at every step.

## The method

### 1. Map the liability model first
- Does the scheme guarantee payments? Under what conditions?
- What does your contract promise customers (guaranteed, technically guaranteed or best effort)?
- Who carries the loss at each step: scheme, you, PSP or merchant? Write it down per payment method.

### 2. Get the data, fast
- Choose the fastest feed the scheme offers: **webhooks > API polling > files > email**.
- Store every dispute with its full context: transaction, merchant, PSP, reason code, amount and deadline.
- Target: **time-to-first-alert under 1 hour** from the scheme notifying you.

### 3. Alert the right people
- Send alerts to the teams who act on them (support, operations, risk), not to a shared inbox.
- Include what they need to act: merchant, amount, deadline and a link to the evidence.

### 4. Define the response workflow
- Who contacts the merchant or PSP for evidence, and how quickly?
- Who decides to contest or accept?
- What happens when the deadline is close and the evidence is missing?

### 5. Close the loop with risk
- Feed dispute rates into merchant risk scores and transaction monitoring.
- Set thresholds that trigger a review, a reserve or a suspension for a merchant.
- Report dispute and chargeback rates per payment method, PSP and merchant every month.

### 6. Phase it sensibly
| Phase | Goal | What ships |
|---|---|---|
| 1. Detect | Never be surprised again | Real-time feed, logging, alerting, manual investigation tools |
| 2. Respond | Contest within deadlines | Workflow, evidence requests, decision rules |
| 3. Integrate | One view across methods | Shared dispute platform, automated evidence, risk feedback |

## Metrics

| Metric | Why it matters |
|---|---|
| Time-to-first-alert | Speed of detection; target under 1 hour |
| Disputes logged with complete data | Data quality; target 99%+ |
| Response rate within deadline | Shows whether the workflow works |
| Win rate on contested disputes | Quality of evidence and decisions |
| Dispute rate per merchant / PSP | An early warning signal for fraud and risk |
| Unrecovered losses | The number finance cares about |

## Anti-patterns

- **"We'll do disputes in phase 2."** Phase 2 starts after the first large unplanned loss.
- **Alerts to a shared inbox.** Everyone sees them, and no one owns them.
- **Treating every payment method the same.** Wallets, BNPL and bank transfers have very different dispute rules. Map each one.
- **Fixing detection but not liability.** Knowing about a dispute fast doesn't help if the contract leaves you holding the loss.
