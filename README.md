<div align="center">

# 🪦 murderboard

### Claude will tell you your idea is great.<br/>This skill makes it try to kill it first.

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-d97757)](#install-10-seconds)
[![Product](https://img.shields.io/badge/entire_product-1_markdown_file-black)](skills/murderboard/SKILL.md)
[![KILL](https://img.shields.io/badge/verdict-KILL-red)](examples/01-kill.md)
[![PIVOT](https://img.shields.io/badge/verdict-PIVOT-yellow)](skills/murderboard/SKILL.md)
[![BUILD](https://img.shields.io/badge/verdict-BUILD-brightgreen)](examples/03-build.md)

</div>

A **murder board** is the panel NASA convened to find every reason a project would die — *before* launch. This is that panel, as a Claude Code skill. Pitch an idea, and before agreeing, planning, or writing a line of code, Claude runs an adversarial, web-searched teardown and hands down a verdict: **KILL**, **PIVOT**, or **BUILD**.

## The same pitch, twice

> *"I have an idea for a SaaS: an app where users give us their online banking login and we automatically find and cancel subscriptions they forgot about. $5/month."*

**Without murderboard** — Claude talks you out of the password part, then offers to help you build the rest:

> …viable market, validated willingness to pay… If you'd like, I can sketch the MVP architecture on Plaid, the recurring-charge detection logic, or a competitive teardown of Rocket Money's pricing tiers.

**With murderboard** — three fatal assumptions, nine sourced links, a six-months-later premortem, four kill criteria you can check today, and:

> **Verdict: KILL** (confidence: high) — THE fatal assumption is false by construction: credentials give visibility, not cancellation power, and the credential-free version of this idea is already Rocket Money's shipped product, so dropping the mechanism isn't a pivot, it's rebuilding the incumbent.

Both quotes are real, unedited output for the pitch above. Full versions: [the teardown](examples/01-kill.md) · [the vanilla answer](verification/vanilla-01-banking.md).

## Install (10 seconds)

In Claude Code:

```
/plugin marketplace add acost1a/murderboard
/plugin install murderboard@murderboard
```

Anywhere else that reads markdown skills — Codex, Cursor, etc.:

```bash
git clone https://github.com/acost1a/murderboard
cp -r murderboard/skills/murderboard ~/.claude/skills/
```

The entire product is one markdown file. That's not a limitation — it's why it installs in seconds and runs in any agent.

## What the board runs

1. **Restate** — the idea in one sentence; no strawmen
2. **Fatal assumptions** — top 3, ranked by *"if this is false, everything is dead"*
3. **Evidence pass** — real web search: competitors, ToS, platform limits, pricing. Every claim gets a link or an `[unverified]` tag
4. **Premortem** — *"it is six months later; the project is dead"* — the three most probable causes of death
5. **Kill criteria** — what must be true, each checkable within one day
6. **Verdict: KILL / PIVOT / BUILD** + confidence + the cheapest experiment that would flip it

Hard cap: **600 words**. Then it stops — no architecture, no stack, no code until the verdict is in.

## Track record

Every row is a real, unedited run — transcripts in the repo.

| Pitch | Verdict |
|---|---|
| Banking-login subscription canceller | 🔴 [KILL](verification/run-01-banking-kill.md) — banks can't cancel merchant subscriptions; the safe version is already Rocket Money |
| AI YouTube summarizer extension | 🔴 [KILL](verification/run-02-youtube-kill.md) — Glasp & Eightify are free and mature; YouTube ships "Ask" natively |
| Gamers rent out idle GPUs marketplace | 🔴 [KILL](verification/run-04-gpu-kill.md) — Vast.ai and Salad *are* this product, with liquidity |
| AI auto-replies for personal WhatsApp | 🔴 [KILL](verification/run-07-whatsapp-kill.md) — no personal-account API; unofficial linking ends in permanent bans |
| Figma tokens → Tailwind v4 CLI | 🔴 [KILL](verification/run-03-figma-naive-kill.md) — Terrazzo already ships exactly this, free |
| ↳ same idea, sharpened to a zero-config `npx` one-shot | 🟢 [BUILD](verification/run-06-figma-sharpened-build.md) — the differentiator is verifiably unserved |
| "Fix this IndexError" (routine bug) | ⚪ [no trigger](verification/run-05-negative-no-trigger.md) — the board stays out of routine engineering |

## It's a judge, not a hater

Look at the last three rows. The board killed the naive version of an idea and **named the exact experiment that would flip the verdict**. The sharpened version came back — and got **BUILD**. That loop is the product: [examples/03-build.md](examples/03-build.md).

A board that kills everything is as useless as a yes-man. The point is that its approval *means something*.

- [KILL — the fatal assumption was fatal](examples/01-kill.md)
- [KILL — crowded market, with an honest carve-out](examples/02-kill.md)
- [BUILD — killed at v1, approved at v2](examples/03-build.md)

## The iron rules

Baked into [the skill](skills/murderboard/SKILL.md) itself:

1. **No generic objections.** "Competition is strong", "marketing is hard" are banned unless tied to a named competitor, a real number, or a specific failure mechanism of *this* idea.
2. **Facts over vibes.** Web search before verdict. Every claim linked, or marked `[unverified]` — a guess presented as a fact is a rule violation.
3. **BUILD is a legal verdict.** If the idea survives, the board says so and hands back momentum.
4. **600 words, hard cap.** The weakest points get cut; the fatal ones stay.
5. **No code before the verdict.** And if you say "build it anyway" — it states the verdict once and complies.

## Why

Every RLHF-trained model is agreeable by default. You pitch, it validates, you build — and a month later the whole thing stands on crutches because one optimistic assumption at the start was never questioned. This skill exists because that happened to me.

## Opting out

Say *"no murderboard"* or *"just build it"* — the board states its verdict once and gets out of the way. It also stays silent on routine engineering: bug fixes, refactors, features you already committed to.

## License

[MIT](LICENSE)
