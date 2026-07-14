The core idea — find and kill forgotten subscriptions — is a proven business (Rocket Money built a large company on exactly this). But the specific mechanic you described, collecting users' online banking logins, is the one part you cannot ship. It's worth separating those two things clearly.

## Why collecting banking credentials is a non-starter

- **It breaks the user's protection with their bank.** Virtually every bank's terms say fraud guarantees are void if the customer shares their credentials with a third party. The moment something goes wrong in any account you've touched, the user eats the loss and you're the defendant.
- **It's a regulatory problem in most markets.** In the EU/UK, accessing account data as a third party requires being a licensed AISP under PSD2/Open Banking — raw credential collection doesn't qualify. In the US there's no license per se, but the CFPB's Section 1033 open-banking rule and bank pressure have pushed the whole industry away from screen-scraping toward OAuth.
- **You become a catastrophic honeypot.** A database of banking usernames and passwords at a $5/month startup is one of the most attractive breach targets imaginable, with liability to match. No serious insurer, bank partner, or payment processor will touch it.

## The legitimate version of the same product

Use a data aggregator — **Plaid, MX, Finicity in the US; TrueLayer or GoCardless in Europe**. The user authenticates directly with their bank via OAuth; you never see or store credentials, you just get read-only transaction data. That transaction feed is all you need to detect recurring charges. This is exactly how Rocket Money, Emma, and Copilot work, and it converts your idea from "uninsurable liability" to "standard fintech stack." Plaid costs roughly $0.30–$1.50 per connected user per month depending on products and volume, which fits inside a $5 price point.

## The actual hard parts to think about

1. **Cancellation is the hard feature, not detection.** Detecting subscriptions from transactions is a weekend of pattern-matching. *Cancelling* them means dealing with thousands of merchants who each have different flows, many deliberately hostile — and the FTC's "click-to-cancel" rule was vacated in court in mid-2025, so US merchants can still make it painful. Rocket Money handles this with a mix of automation and human agents, and it's their biggest operational cost. At $5/month flat, a few concierge cancellations can wipe out a year of margin for that user. Consider detection + guided self-cancel (deep links, prewritten scripts, cancellation letters) as the MVP, with full-service cancellation as a higher tier.
2. **Competition and differentiation.** Rocket Money ($6–12/mo), Emma, and bank-native features (Chase and Capital One now surface recurring charges for free) already exist. "Cheaper Rocket Money" is a tough wedge; a niche (freelancers' business subscriptions, family plan management, a specific country underserved by the incumbents) is a stronger one.
3. **Compliance you still need even doing it right:** SOC 2 for the aggregators to onboard you, GLBA-adjacent data handling, and clear consent flows for acting on a user's behalf with merchants.

**Bottom line:** viable market, validated willingness to pay, but rebuild the architecture around an OAuth aggregator with read-only access — never raw credentials — and treat cancellation execution, not detection, as the product's real moat and real cost center. If you'd like, I can sketch the MVP architecture on Plaid, the recurring-charge detection logic, or a competitive teardown of Rocket Money's pricing tiers.
