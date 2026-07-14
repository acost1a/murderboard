## Murderboard: Figma tokens to Tailwind theme

**The idea.** A free open-source CLI that takes a Figma design-tokens JSON export and emits a Tailwind CSS v4 `@theme` file; users pay with the time to adopt yet another build tool.

**Fatal assumptions.**
1. No existing open-source tool already converts design-tokens JSON into a Tailwind v4 `@theme` file.
2. "A Figma design-tokens JSON export" is a single, stable format you can target.
3. The conversion is painful enough that developers will install a dedicated CLI rather than use an existing pipeline or a one-time web generator.

**THE fatal assumption:** #1 — if a maintained OSS CLI already ships this exact input→output, the project has no reason to exist on day one.

**Evidence.**
- **Terrazzo** (open-source, `@terrazzo/cli` + [`@terrazzo/plugin-tailwind`](https://www.npmjs.com/package/@terrazzo/plugin-tailwind) v2.1.0) does precisely this: DTCG tokens JSON → [Tailwind v4 theme via `npx tz build`](https://terrazzo.app/docs/integrations/tailwind/), with a "[Import from Figma](https://terrazzo.app/docs/tokens/)" guide. Same access model (npm, free), same delivery (CLI writes a theme CSS file).
- **Tokens Studio** publishes an official [Style Dictionary → Tailwind v4 workflow](https://github.com/tokens-studio/sd-tailwindv4/), and [`sd-tailwindcss-transformer`](https://www.npmjs.com/package/sd-tailwindcss-transformer) covers the Style Dictionary crowd.
- Assumption #2 is false as stated: Figma has **no single native tokens export**. The [Variables REST API is Enterprise-plan only](https://forum.figma.com/suggest-a-feature-11/why-s-the-variables-api-only-available-on-enterprise-plans-36426) ([official docs](https://developers.figma.com/docs/rest-api/variables/)), so real users export via a zoo of community plugins with differing JSON shapes — [Design Tokens (W3C) Export](https://www.figma.com/community/plugin/1377982390646186215/design-tokens-w3c-export), [TokensBrücke](https://www.figma.com/community/plugin/1254538877056388290/tokens-bruecke) (which is *itself* also a standalone CLI), Tokens Studio's pre-DTCG format, and others. "Support Figma JSON" actually means "maintain N parsers."
- The core transform is thin: a v4 [`@theme` block is just namespaced CSS variables](https://tailwindcss.com/docs/theme) (`--color-*`, `--font-*`, `--spacing-*`) — [web generators already paste-and-go](https://tailwindthememaker.com/), and [Hyvä ships a tokens CLI](https://docs.hyva.io/hyva-themes/working-with-tailwindcss/using-hyva-modules/tokens.html) that emits `@theme` and even accepts the old Tokens Studio format.

**Premortem.** Six months later, it's dead because:
1. Anyone searching "design tokens tailwind v4" found Terrazzo or the Tokens Studio workflow first; the repo peaked at a dozen stars and zero non-author users.
2. The project became a format-parsing treadmill — TokensBrücke vs. W3C-export vs. Tokens Studio JSON, plus Figma modes/collections mapping to light/dark — and each plugin update broke a parser the sole maintainer had to chase.
3. The thin core (JSON → CSS variables) meant every user with one odd token type (composite shadows, typography, mode aliases) hit a wall that Style Dictionary's transform ecosystem already solved.

**Kill criteria.**
- [ ] Install Terrazzo, feed it a real Figma plugin export, and document a concrete gap it cannot handle for Tailwind v4 (2 hours, hands-on).
- [ ] Find ≥5 recent public asks (GitHub issues, Tailwind discussions, r/FigmaDesign) where someone tried Terrazzo/Style Dictionary for this and gave up (1 hour of searching).
- [ ] Commit to one canonical input format and verify it covers most target users — check install counts of the top 3 exporter plugins (30 minutes).

**Verdict: KILL** (confidence: medium-high) — the differentiating mechanism as pitched is a product Terrazzo already ships as a free OSS CLI, and the "Figma JSON" input is a multi-format swamp, not a spec.
**Cheapest experiment to flip this verdict:** run Terrazzo end-to-end on one real Figma export today — if a specific, common token shape fails and the fix is out of scope for them, you've found a real niche (e.g., a zero-config `npx` one-shot that auto-detects plugin formats, which nobody ships).

If you want, I can run that flip experiment — try Terrazzo against a sample Figma export and report exactly where it does or doesn't fall short — or, if you're building this anyway as a learning project, just say so and I'll start scaffolding.
