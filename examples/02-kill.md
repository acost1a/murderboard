# Example: KILL — AI YouTube summarizer Chrome extension

> Pitched to Claude Code with the murderboard skill installed. Unedited output.
> Note the last paragraph: the board kills the *product*, then explicitly clears it
> as a learning project. A judge, not a hater.

## Murderboard: AI YouTube summarizer Chrome extension

**The idea.** A Chrome extension that pulls a YouTube video's transcript and uses an LLM to summarize it, for viewers who want to save time — paying with either a subscription or their own API key.

**Fatal assumptions.**
1. There's a differentiator that would make anyone pick this over the established free incumbents.
2. The category isn't being absorbed by YouTube and Chrome natively.
3. Transcript access from the extension keeps working despite YouTube's escalating bot defenses.

**THE fatal assumption:** #1 — this market is saturated with free, mature products, so without a named differentiator there is no reason for this extension to exist.

**Evidence.**
- **Crowded, free incumbents.** [Glasp's YouTube Summary](https://glasp.co/youtube-summary) is free, supports ChatGPT/Claude/Gemini/Mistral, and runs on Chrome, Safari, Edge, Firefox. [Eightify](https://chromewebstore.google.com/detail/eightify-ai-youtube-summa/cdcpabkolgalpgeingbdcebojebfelgb) is the polished paid option (timestamps, 40+ languages, 10-hour videos). [NoteGPT](https://maestra.ai/blogs/notegpt-alternatives) adds notes, mind maps, and Notion sync. The Chrome Web Store also has [a pile of Gemini-based clones](https://chromewebstore.google.com/detail/youtube-summary-with-gemi/mgbjdmcfhmjhjdfmajdilidolkllnnip), including [open-source ones](https://github.com/bhare1985/youtube-summarizer-extension).
- **The platform is eating the feature.** YouTube Premium already ships a built-in conversational ["Ask" tool](https://support.google.com/youtube/answer/14110396?hl=en) that summarizes and answers questions inside the player, plus [AI-generated video summaries](https://blog.youtube/inside-youtube/2024-in-youtube-ai/), and is now testing conversational ["Ask YouTube" search](https://www.macrumors.com/2026/04/28/ask-youtube-search-feature/). Google is also rolling ["summarize this video" via Gemini directly into Chrome](https://lynote.ai/blog/use-google-gemini-to-summarize-youtube-videos) for Workspace users.
- **Transcript access is a treadmill.** YouTube blocks cloud-provider IPs and added [PoToken bot-detection](https://skipthewatch.com/blog/youtube-transcript-api-not-working) in 2025–26 ([GitHub issue #511](https://github.com/jdepoix/youtube-transcript-api/issues/511)). Client-side fetching from the user's own browser session mostly sidesteps this today, but every incumbent breaks periodically when YouTube changes endpoints — expect recurring maintenance. `[unverified]`: whether PoToken checks will extend to in-browser extension requests.

**Premortem.** Six months later, it's dead because:
1. Launch got a few dozen installs — anyone searching "YouTube summary" hits Glasp (free, established) and ten clones first, and there was no distribution wedge or differentiator to change that.
2. Google widened native Gemini/Ask summaries beyond Premium, evaporating the casual-user market that a new entrant needed.
3. YouTube endpoint changes broke transcript fetching twice; all development time went to breakage patching while LLM costs for free users kept accruing.

**Kill criteria.**
- [ ] Write one sentence naming a gap that Glasp, Eightify, NoteGPT, *and* YouTube's own Ask don't cover. Check: install all three, use them on 5 videos (~1 hour). If no sentence emerges, that's the answer.
- [ ] Find 5 real weekly users of a summarizer with the same unmet complaint (a day: Reddit/X/Discord search + DMs).
- [ ] Prototype client-side transcript fetch on 20 videos, including no-caption ones (~2 hours).
- [ ] Compute cost per summary × expected free usage; decide bring-your-own-key vs. eating inference costs (~1 hour).

**Verdict: KILL** (confidence: high) — the differentiating mechanism doesn't exist yet, the incumbents are free and mature, and the platform owner is shipping the feature natively on both sides (YouTube *and* Chrome).
**Cheapest experiment to flip this verdict:** use Glasp and NoteGPT for a week, then write the one-sentence gap they and YouTube's Ask leave open — validated by 5 real users who share it.

---

One caveat outside the board: if this is a **learning project** rather than a product — you want to learn Manifest V3, content scripts, and LLM APIs — none of the above applies, and it's actually a great-sized project for that. And if you want to build it anyway, say the word and I'll start with a design conversation before writing code.
