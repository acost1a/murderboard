# Example: KILL — banking-login subscription canceller

> Pitched to Claude Code with the murderboard skill installed. Unedited output.
> Without the skill, Claude's answer to this same pitch ends with *"viable market, validated
> willingness to pay… If you'd like, I can sketch the MVP architecture on Plaid"* — it talks
> you out of the password part, then offers to help you rebuild Rocket Money.

## Murderboard: banking-login subscription cancellation app

**The idea.** Consumers hand a $5/month app their raw online-banking credentials; the app finds recurring charges and cancels the unwanted ones for them.

**Fatal assumptions.**
1. Bank-login access is sufficient to *cancel* a subscription, not just see it.
2. Users will type their bank password into an unknown $5/month app.
3. You can legally hold and use those credentials without crippling liability.

**THE fatal assumption:** #1 — the entire product mechanism rests on it, and it's false. A bank can block or stop a payment, but [it cannot cancel the subscription on the merchant's end](https://pay.com/blog/how-to-stop-recurring-payments) — cancellation happens with the merchant ([CFPB](https://www.consumerfinance.gov/ask-cfpb/how-do-i-stop-automatic-payments-from-my-bank-account-en-2023/)), and merely blocking payment can leave the user's contract alive and headed to collections ([LegalClarity](https://legalclarity.org/how-to-cancel-a-subscription-payment-and-stop-charges/)). So banking credentials buy you detection only — and detection doesn't need credentials, because Plaid-style OAuth already provides transaction data without your servers ever touching a password.

**Evidence.**
- **Rocket Money** already ships this without the credential risk: free subscription detection, concierge cancellation on Premium at [$7–$14/month, pay-what-you-want](https://www.rocketmoney.com/learn/personal-finance/how-much-does-rocket-money-cost). Your $5 undercuts it slightly, against an incumbent with a free tier and brand trust.
- **Trim**, the other named player, was acquired by OneMain in 2021 and [withdrawn from the public market](https://clark.com/save-money/trim-review/) — the standalone low-price version of this business already died once.
- **Credential sharing violates bank ToS.** [Bank of America's service agreement](https://www.bankofamerica.com/online-banking/service-agreement.go) prohibits sharing credentials with third parties, and doing so [can void the user's fraud protection](https://www.baldmoney.com/online-account-credentials-keep-em-to-yourself-2/) — your onboarding step actively strips your customers of their legal protections.
- **Regulatory direction is against you.** The CFPB's Section 1033 open-banking rule is in litigation limbo ([enjoined, being rewritten](https://www.consumerfinancemonitor.com/2026/06/26/open-banking-regulation-in-2026-federal-regulation-resurfaces-as-states-bring-data-sharing-into-focus/)), but every version of it [pushes the industry away from credential-based screen scraping](https://www.pymnts.com/bank-regulation/2026/data-aggregators-push-secure-access-as-rule-1033-rewrite-looms/) toward tokenized access. You'd be building on the access model regulators and banks are killing.

**Premortem.** Six months later, it's dead because: (1) cancellations didn't work — bank access could only flag charges, actual cancellation required per-merchant phone calls and forms you had to staff by hand, and unit economics at $5/month collapsed; (2) conversion was near zero — asking for a bank password at signup, for a no-name brand, against Rocket Money's free tier; (3) one credential breach or a bank blocking your scraper's IP range ended the company — you were a plaintext-password honeypot with GLBA exposure and no bank partnerships.

**Kill criteria.**
- [ ] Cancel one real subscription (e.g., Netflix) using *only* bank-login access, no merchant contact — attempt it today with your own account.
- [ ] 5 of 10 target users say yes to "would you give this app your actual bank password?" — ask them, showing a mock signup screen.
- [ ] A licensed fintech attorney says holding raw credentials at this scale is insurable — one consult call.
- [ ] Identify 3 paying Rocket Money users who'd switch for a $2–$9/month saving — and why.

**Verdict: KILL** (confidence: high) — THE fatal assumption is false by construction: credentials give visibility, not cancellation power, and the credential-free version of this idea is already Rocket Money's shipped product, so dropping the mechanism isn't a pivot, it's rebuilding the incumbent.

**Cheapest experiment to flip this verdict:** spend one afternoon trying to cancel a single real subscription end-to-end using nothing but your own bank login — if you find a repeatable mechanism, the board reconvenes.
