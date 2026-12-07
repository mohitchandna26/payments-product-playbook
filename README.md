# Payments Product Playbook

How I approach payments product work, written down so others can reuse it, argue with it or improve it.

These frameworks come from 15+ years of building merchant platforms, local payment method integrations and onboarding infrastructure across Europe, the Middle East, APAC and the US. They are deliberately generic: no employer data and no customer names, just the patterns that held up.

## Who this is for

- **Payments PMs** launching a payment method, rebuilding onboarding or retiring a legacy platform
- **Product leaders** who need a shared language with engineering, risk, compliance and commercial teams
- **Founders and operators at PSPs and fintechs** deciding what to build next

## The frameworks

| # | Framework | Use it when |
|---|---|---|
| 01 | [Standardise before you automate](frameworks/01-standardise-before-you-automate.md) | Onboarding or ops is slow and everyone wants to "automate it" |
| 02 | [Local payment method launch checklist](frameworks/02-lpm-launch-checklist.md) | You're adding a wallet, A2A, BNPL or cash method to your stack |
| 03 | [Legacy platform sunset playbook](frameworks/03-legacy-sunset-playbook.md) | A monolith is slowing you down but still carries live traffic |
| 04 | [Dispute & chargeback readiness](frameworks/04-dispute-chargeback-readiness.md) | You're launching a method or seeing unexpected chargeback losses |

Coming next: recurring and tokenised payments design, and pricing payment methods for PSPs.

## How to use these

Each framework follows the same structure:

1. **The problem**: what it looks like from the inside
2. **The principle**: the one idea to remember
3. **The method**: steps, templates and questions to ask
4. **Metrics**: how you know it's working
5. **Anti-patterns**: what I've seen go wrong

Copy them, adapt them, and open an issue if you disagree. That's the point.

## About

Maintained by [Mohit Chandna](https://www.linkedin.com/in/mohitchandna26/), Group Product Manager in payments, based in Berlin.

Licensed under [CC BY 4.0](LICENSE): reuse freely with attribution.
