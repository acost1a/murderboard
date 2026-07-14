## Murderboard: AI auto-replies for personal WhatsApp

**The idea.** iPhone users pay $6/month to link their personal WhatsApp account to an app that auto-replies to incoming messages with AI written in their style.

**Fatal assumptions.**
1. WhatsApp permits programmatic access to *personal* accounts.
2. An iPhone app can see and answer WhatsApp messages at all.
3. People will pay $6/month to let an AI impersonate them to friends and family.

**THE fatal assumption:** #1 — every feature depends on reading and sending messages on a personal account, and there is no sanctioned way to do that.

**Evidence.**
- There is no official API for personal WhatsApp accounts. Linking one to an unofficial tool explicitly violates WhatsApp's Terms of Service, is detected via ML (message velocity, automation signatures on WhatsApp Web sessions), and results in **permanent, unappealable bans** — industry estimates put it at roughly 1 in 5 accounts banned within a year on unofficial APIs ([bot.space risk analysis](https://www.bot.space/blog/whatsapp-api-vs-unofficial-tools-a-complete-risk-reward-analysis-for-2025), [getkanal](https://getkanal.com/blog/whatsapp-account-banned-how-to-fix)).
- The official Cloud API is business-only: a number **cannot** be registered while it's active on WhatsApp Messenger ([Meta docs](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers), [Rapidbott](https://docs.rapidbott.com/help-center/platform/whatsapp-channel/connect-with-whatsapp-cloud-api/using-a-phone-number-already-in-use-with-whatsapp-app)). Your target user would have to abandon their personal account to go legit — which kills the premise.
- iOS is why this category doesn't exist on iPhone: third-party apps can't read other apps' notifications or reply in the background, unlike Android's notification-listener API ([privyr](https://www.privyr.com/blog/auto-reply-in-whatsapp/)). Your "iPhone app" would really be a **server** holding the user's QR-linked WhatsApp Web session — you'd custody their entire message history, and each linked session is itself the ban-trigger above.
- Competitors: [AutoResponder.ai](https://www.autoresponder.ai/whatsapp) (Android, since 2015, already has ChatGPT/Gemini replies), [WhatsAuto](https://play.google.com/store/apps/details?id=com.guibais.whatsauto&hl=en_US) (free), and an iOS [AutoResponder for WA](https://apps.apple.com/us/app/autoresponder-for-wa/id6587565910) at **$3.99/month** using the same unofficial QR-link approach — so the incumbent undercuts your price *and* absorbs the ban risk you'd share.
- App Store risk: apps facilitating unauthorized use of a third-party service violate Apple guideline 5.2.2 — rejection or delayed takedown at Meta's request `[unverified: whether Apple would act pre- or post-launch]`.

**Premortem.** Six months later, it's dead because:
1. **Users' personal accounts got banned.** A wave of permanent WhatsApp bans → 1-star reviews, chargebacks, and possibly liability claims from people who lost a decade of chats.
2. **Meta or Apple pulled the plug.** Meta enforces against unofficial-session tooling; Apple removes the app on a trademark/ToS complaint. Revenue goes to zero overnight with no recourse.
3. **The product repelled its own users.** An AI answering your mother "in your style" that gets one fact wrong is a trust-destroying event, not a convenience; trial-to-paid conversion collapses.

**Kill criteria.**
- [ ] Read [WhatsApp's ToS](https://www.whatsapp.com/legal/terms-of-service) §"Acceptable Use" — confirm unofficial clients/automation are actually permitted (they aren't).
- [ ] Run a burner personal account on an unofficial gateway (e.g. Baileys) auto-replying for 7 days — does it survive?
- [ ] Email 5 target users: "Would you let an AI reply to your personal chats unsupervised, knowing a ban risk exists?" — get 3 yeses.
- [ ] Check Apple guideline 5.2.2 against "connects to your personal WhatsApp" in the app description.

**Verdict: KILL** (confidence: high) — the differentiating mechanism (personal account + iPhone + unattended auto-reply) is precisely what WhatsApp forbids and iOS cannot do; the only compliant shape is a business-API tool, a market WATI/SleekFlow/AutoResponder already ship.
**Cheapest experiment to flip this verdict:** the 7-day burner-account test above surviving cleanly at realistic message volume — though even then you're building on a permanently revocable foundation.
