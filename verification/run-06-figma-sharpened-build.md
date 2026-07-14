Evidence is in. Here's the board's ruling:

## Murderboard: token JSON to Tailwind theme

**The idea.** A free, zero-config `npx` one-shot that auto-detects which Figma tokens plugin produced a JSON export and prints a Tailwind v4 `@theme` block; users pay with trust in unreviewed output.

**Fatal assumptions.**
1. **Zero-config mapping is possible** — arbitrary exported token trees can be mapped onto Tailwind's fixed namespaces (`--color-*`, `--spacing-*`, `--font-*`…) without asking the user anything, including when exports contain multiple token sets, themes, aliases, and math expressions.
2. The three formats have unambiguous fingerprints, so auto-detection never guesses wrong silently.
3. There's a recurring paste-and-go moment that the config-based incumbents genuinely fail to serve.

**THE fatal assumption:** #1 — if real exports require even one human decision (which theme? which set wins a collision?), "zero-config" collapses into "config, but hidden," and the output isn't "ready."

**Evidence.**
- The incumbent path is [Style Dictionary + @tokens-studio/sd-transforms](https://github.com/tokens-studio/sd-transforms), and Tokens Studio maintains an official [sd-tailwindv4 example workflow](https://github.com/tokens-studio/sd-tailwindv4/) — all pipeline-and-config, none one-shot. Your differentiator is real.
- [Terrazzo](https://github.com/terrazzoapp/terrazzo) (ex-Cobalt) ships [@terrazzo/plugin-tailwind](https://www.npmjs.com/package/@terrazzo/plugin-tailwind) generating Tailwind v4 themes from DTCG tokens — but requires installing CLI + two plugins + a config with explicit token→utility mappings. Notably: they chose explicit mapping, which hints zero-config inference has real edges.
- Closest zero-config prior art is [hyva-tokens](https://docs.hyva.io/hyva-themes/working-with-tailwindcss/using-hyva-modules/tokens.html), which emits `@theme` by default — but it's locked inside the Hyvä/Magento ecosystem.
- No general-purpose zero-config npx one-shot surfaced in any search `[unverified as absent — npm search still needed]`.
- Platform reality: the [DTCG format](https://tasteprofile.io/blog/w3c-dtcg-design-tokens-practical-guide) is still a moving draft, and Tokens Studio's legacy format (`value`) vs DTCG (`$value`) diverge — detectable, but a maintenance treadmill across three upstream plugins.

**Premortem.**
1. Real Tokens Studio exports arrive with multiple sets, `$themes`, cross-set aliases, math strings (`{spacing.base} * 2`), and composite typography/shadow tokens that don't map 1:1 into `@theme`. The tool prints a half-right block, the user spends an hour debugging it, and returns to sd-transforms.
2. Tokens Studio (which already maintains the sd-tailwindv4 path) or Terrazzo ships a `--zero-config` preset; incumbents with distribution absorb the feature in a release.
3. Format drift: a plugin update changes export shape, detection mis-fires, issues pile up on a free tool with no revenue, and it rots within two release cycles.

**Kill criteria.**
- [ ] Collect one real export per plugin (docs/example repos) and hand-write the ideal `@theme` for each; ≥90% of tokens map with zero human decisions — half a day.
- [ ] `npm search` + GitHub search confirms no existing general-purpose one-shot — 30 minutes.
- [ ] Each format has a structural fingerprint (`$metadata`/`$themes` vs `$value` vs TokensBruecke markers) that makes detection deterministic, verified against the samples — 1–2 hours.
- [ ] A defensible zero-config answer exists for multi-theme exports (e.g., "default theme wins, others become CSS variants") that you'd accept as a user — decide against the real samples.

**Verdict: BUILD** (confidence: medium) — the differentiator (zero-config, one-shot) is genuinely unserved by any named competitor, and the fatal assumption is cheaply testable before writing the tool.
**Cheapest experiment to flip this verdict:** take one real multi-set Tokens Studio export and hand-write its `@theme` block — if you can't do it without making a config-like decision, zero-config is dead and this becomes "Terrazzo with defaults."

---

The board says build, with one gate: the first kill criterion doubles as the natural first step of development — grab real sample exports from all three plugins and prove the mapping before writing any CLI scaffolding. Since you're set on building it, the next step is the brainstorming skill to pin down requirements (naming conventions for output variables, multi-theme behavior, stdin vs file arg, etc.). Want me to proceed with that, or run the sample-export experiment first?
