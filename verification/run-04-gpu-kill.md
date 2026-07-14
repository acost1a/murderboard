## Murderboard: gamers rent idle GPUs marketplace

**The idea.** A two-sided marketplace where gamers list their idle consumer GPUs for money, and AI developers rent them as cheap training compute.

**Fatal assumptions.**
1. There is room for a *new* P2P consumer-GPU marketplace — i.e., nobody already ships this exact product with liquidity on both sides.
2. Consumer GPUs on residential internet are viable for *training* (not just inference/rendering).
3. Gamers will supply reliably at prices that undercut the incumbents while still netting meaningful income after electricity.

**THE fatal assumption:** #1 — if the exact product already exists with a liquid market, you're not building a marketplace, you're bidding against one on price from zero liquidity.

**Evidence.**
- **This product exists, twice over.** [Vast.ai](https://vast.ai/) is precisely this: a P2P marketplace where hobbyists and miners list consumer cards; an [RTX 4090 rents for $0.29–0.50/hr](https://vast.ai/pricing/gpu/RTX-4090) vs ~$2.79/hr on AWS. [Salad](https://salad.com/download-high-end) is precisely the *gamer-branded* version — install an app, earn PayPal balance or Steam games. Buyers would need a named reason to leave a liquid market for an empty one; sellers would need beat-the-market payouts.
- **Supply-side economics are thin.** Real 4090 hosts report roughly [$90–350/month *before* electricity](https://earnifyhub.com/learning-guides/make-money-renting-out-gpu-2026), and a 4090 running hard costs ~$35–50/month in power. Also: a gamer's GPU isn't idle when they game — supply vanishes exactly at peak evening hours.
- **"Training" is the weakest workload for this hardware.** Consumer uplinks average [~60 Mbps against training's enormous gradient-sync traffic](https://epoch.ai/gradient-updates/how-far-can-decentralized-training-over-the-internet-scale); 4090s have 24GB VRAM and no fast interconnect. Practitioners describe DePIN-style compute as fine for ["the half of your workload that can handle a little chaos, and a trap for the half that can't"](https://www.buildmvpfast.com/blog/depin-gpu-inference-io-net-akash-below-aws-2026) — which is why these networks skew toward inference and rendering. Even the crypto-funded entrants ([io.net, Akash, Render](https://io.net/blog/io-net-vs-akash-vs-render-network-which-decentralized-platform-actually-delivers)) struggle: Akash's GPU capacity [contracted 57% quarter-over-quarter](https://yellow.com/research/ai-compute-demand-crypto-gpu-networks-gap-2026).

**Premortem.** Six months in, the project is dead because:
1. **Cold-start against Vast.ai's liquidity.** Your first buyers search "rent 4090," find Vast at $0.29/hr with reliability ratings, and never see your empty listings page.
2. **The training workloads never came.** Buyers who tried a home-hosted box hit checkpoint-upload crawl and evening disconnects (host launched a game), and went back to RunPod spot instances.
3. **Supply churned out.** Hosts did the math — ~$4/day gross minus power — and uninstalled.

**Kill criteria.**
- [ ] Interview 5 people who currently pay for training compute; at least 2 name a specific reason Vast.ai/RunPod fails them that a new marketplace fixes.
- [ ] Rent one *home-hosted* Vast.ai 4090 (~$5) and run a real fine-tune; confirm data upload + checkpointing doesn't dominate wall-clock.
- [ ] Spreadsheet: a host can net >$100/month after electricity at a price *below* Vast's $0.29/hr floor. (It can't at plausible utilization — prove me wrong.)
- [ ] Name one workload segment Vast, Salad, and io.net structurally cannot serve.

**Verdict: KILL** (confidence: high) — Vast.ai and Salad already ship this exact access model and delivery, with liquidity, and the differentiating workload (training) is the one consumer hardware serves worst.
**Cheapest experiment to flip this verdict:** the 5 buyer interviews above — if churned Vast/RunPod users converge on one unmet need, that need (not "a marketplace") is the idea worth boarding next.

Sources: [Vast.ai 4090 pricing](https://vast.ai/pricing/gpu/RTX-4090), [Salad](https://salad.com/download-high-end), [GPU rental earnings guide](https://earnifyhub.com/learning-guides/make-money-renting-out-gpu-2026), [Epoch AI on decentralized training](https://epoch.ai/gradient-updates/how-far-can-decentralized-training-over-the-internet-scale), [DePIN inference analysis](https://www.buildmvpfast.com/blog/depin-gpu-inference-io-net-akash-below-aws-2026), [io.net vs Akash vs Render](https://io.net/blog/io-net-vs-akash-vs-render-network-which-decentralized-platform-actually-delivers), [Yellow research on DePIN capacity](https://yellow.com/research/ai-compute-demand-crypto-gpu-networks-gap-2026)
