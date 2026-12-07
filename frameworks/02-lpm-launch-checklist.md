# 02 · Local payment method launch checklist

> A payment method isn't launched when the API call works. It's launched when operations, finance and risk can run it without you.

## The problem

Teams treat a new local payment method (LPM) as an integration project: connect to the scheme's API, pass certification, go live. Then the real questions arrive:

- How do merchants get enrolled, and who approves them?
- Who notices a dispute, and how fast?
- Why don't the settlement files reconcile?
- Can we refund 90 days later? Partially?
- What happens when a merchant's account at the scheme is closed?

Each gap becomes an incident, a manual workaround or an unexpected loss.

## The principle

**Design the whole lifecycle before you write the connector:** enrol → pay → refund → dispute → settle → suspend.

## The checklist

### 1. Commercial & strategy
- [ ] Which customers or PSPs are asking for it, and what revenue is attached?
- [ ] Which markets and currencies, and what share of local e-commerce does it hold?
- [ ] Contract model: are you the merchant of record, a payment facilitator, or processing only?
- [ ] Pricing: scheme cost, your margin, and any incentives (for example, for native refunds)

### 2. Merchant enrolment
- [ ] Enrolment type: automated by API, manual through a portal, or none needed
- [ ] Can activation be instant, or does the scheme have to approve first?
- [ ] Merchant restrictions: prohibited countries, industries and categories
- [ ] Can merchants be enrolled programmatically through *your* API, not just internally?
- [ ] Enrolment status lifecycle (pending → active → suspended → closed) and webhooks

### 3. Payment flows
- [ ] Supported flows: redirect, QR, app-to-app, push notification, embedded
- [ ] One-off, recurring (mandate-based) and one-click (credentials on file)
- [ ] Timeouts and expiry behaviour, and what the shopper sees on failure
- [ ] Hosted payment page vs. direct integration, and the mobile experience

### 4. Refunds
- [ ] Full and partial refunds; the refund window
- [ ] Native refund API vs. off-scheme refund (for example, by bank transfer), and when to use each
- [ ] How do refunds behave after settlement, or after the merchant is suspended?

### 5. Disputes & chargebacks
- [ ] Does the scheme guarantee payments? What do you guarantee to merchants?
- [ ] Dispute data feed: webhooks, API, files or email, and how fast it arrives
- [ ] Internal alerting: time-to-first-alert target (aim for under 1 hour)
- [ ] Who investigates, who contacts the merchant or PSP, and who carries the liability?

### 6. Settlement & reconciliation
- [ ] Settlement model: who collects funds, bulk vs. per transaction, currency
- [ ] Settlement and report file formats; automated vs. manual processing
- [ ] Reconciliation rules for success-after-failure and late status updates

### 7. Risk, legal & compliance
- [ ] Risk classification and reassessment date
- [ ] Privacy impact assessment
- [ ] Transaction monitoring rules specific to this method

### 8. Operational readiness
- [ ] Runbook, monitoring dashboards and alert thresholds
- [ ] Support macros and an escalation path to the scheme
- [ ] Test plan covering every flow above, plus scheme certification
- [ ] Formal acceptance into service with sign-off from engineering, operations, finance and risk

### 9. Go-to-market
- [ ] Positioning: why this method, for which merchants, in which markets
- [ ] Developer docs and sandbox ready before the announcement
- [ ] Pilot merchants identified, with success criteria for scaling up

## Metrics

| Metric | Target to set |
|---|---|
| Time from contract to first live transaction | Benchmark across launches |
| Conversion rate vs. the market's alternative methods | The reason the method exists |
| Enrolment time (request → active) | Instant where the scheme allows it |
| Manual-intervention rate (refunds, disputes, recon) | Trending to near zero |
| Time-to-first-alert on disputes | < 1 hour |

## Anti-patterns

- **"Phase 2" for disputes.** That phase only arrives after the first unexpected invoice.
- **Building for one big customer only.** Fine for a pilot, but decide upfront whether enrolment will ever open to everyone.
- **Ignoring suspension.** Merchants get closed, accounts get frozen, schemes change rules. You need a reliable way to switch a method off per merchant.
