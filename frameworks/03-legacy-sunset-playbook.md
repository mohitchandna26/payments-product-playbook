# 03 · Legacy platform sunset playbook

> You don't retire a monolith by building something new. You retire it by moving every live capability, customer and record off it, and proving that you have.

## The problem

Every payments company of a certain age has one: the system that does onboarding, enrolment, configuration and half a dozen other jobs, built years ago and still carrying most of the traffic. The new platform exists, but:

- New features keep landing on the old system "because it's faster"
- Customers integrated years ago and won't migrate without a reason
- Nobody is sure which downstream jobs still read from the old database
- The sunset date keeps moving

## The principle

**Freeze, decouple, migrate, prove, switch off.** Treat the sunset as a product with customers, a roadmap and success metrics, not as an engineering clean-up.

## The method

### 1. Freeze
- Announce a **feature freeze** on the legacy system with a clear exception process (security and regulatory fixes only).
- Give every team the same answer: "New capability goes on the new platform."

### 2. Decouple
- Separate capabilities that were tangled together in the monolith. For example, split **merchant identity and status** (one domain) from **payment-method enrolment and configuration** (another).
- Define clear ownership and interfaces: events and webhooks between domains, not shared databases.

### 3. Build a migration path customers want
- Make the new path **better**, not just newer: a single API, standard statuses, webhooks and instant enrolment.
- Rank payment methods and capabilities by **customer demand and revenue**, not by technical ease.
- Where native rebuilds won't land before the deadline, use a **bridge**: the new API accepts the request and routes to legacy behind the scenes, so customers migrate once.

### 4. Migrate the data
- Move historical records and statuses so status checks through the old and new APIs return the same answer.
- Run both systems in parallel and compare results before switching reads over.

### 5. Prove it
- Track a **sunset dashboard**: traffic share on legacy vs. new, customers still on legacy endpoints, and jobs still reading legacy data.
- Make the remaining dependencies visible to leadership every month.

### 6. Switch off
- Retire in stages: writes first, then reads, then infrastructure.
- Keep a rollback window, then delete without sentiment.

## Metrics

| Metric | Why |
|---|---|
| Share of new onboarding and enrolment via the new platform | The leading indicator of adoption |
| Customers still integrated with legacy endpoints | Your migration backlog |
| Payment methods supported on the new platform vs. on legacy | Your parity gap |
| Legacy dependencies remaining (jobs, reports, integrations) | What actually blocks switch-off |
| Incidents during migration | Must stay flat, or trust collapses |

## Anti-patterns

- **Freezing without a better alternative.** Teams route around the freeze.
- **Migrating by technical convenience instead of customer value.** You burn the timeline on low-traffic work.
- **"We'll migrate the data at the end."** Data migration is where hidden dependencies show up. Start early.
- **No owner for the sunset.** If it's everyone's side project, the date will move every quarter.
