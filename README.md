# Saysheji OS Content Engine

**Most content tools ask what you want to post. This one asks what your business needs, then tells you what to post, how much of it, and in what order.**

A Claude Code skill for small business owners who make their own content. You give it a business objective and how much you can actually produce in a week. It diagnoses where your funnel is leaking, proposes a mainline angle, works out how many pieces of which format this run needs, hands you one sheet to approve, and only then writes anything.

Built for Malaysian Chinese SME owners. Covers Facebook, Instagram, short video (TikTok / Reels) and Xiaohongshu.

## Install

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-content-engine
```

Then just talk to it: 「帮我规划这个月的内容」 · "plan my content for this month" · 「我的内容为什么没人看」.

## Three things it does differently

**The ratios are derived, not copied.** No research supports any funnel-stage content ratio. Not 80/20, not 4-1-1, not 70/20/10 (that last one is a risk-allocation model that got misquoted into a funnel model). So this engine refuses to hand you a ratio off a poster. It derives one from your actual weekly capacity, your funnel diagnosis, and your runway: **capacity caps it, objective shapes it, diagnosis adjusts it, format lands it.**

**You approve one sheet, not twenty drafts.** The single human decision point is a sheet of 8 to 20 content seeds. Everything downstream, the full content map with all its slots and cross-links, is derived mechanically and can be regenerated. Nobody reviews twenty pieces one by one. **Scale should serve human judgement, not drown it.**

**It refuses.** Too few followers for a ratio to mean anything, and it stops and hands you an audience-acquisition brief instead. No real material to write from, and it stops and hands you capture instructions instead. **"You don't have the material yet, go get it" is a correct output, not a failure.**

## How a run goes

| | | Who decides |
|---|---|---|
| **L0** | Objective, deadline, weekly capacity, platforms and follower counts | You answer |
| **L0.5** | Scale gate: too small and no ratio is produced | The gate |
| **L1** | Funnel diagnosis across 17 barriers, with an evidence ladder | Engine |
| **L2** | Mainline: 2 to 3 reframe cards | **You pick one** |
| **L3** | Package: how many of each format, on how many platforms | Engine proposes, you can change numbers |
| **L4** | Seed sheet | **You approve, line by line. The only time.** |
| **L5** | Content map: every slot, every link | Engine (pure function) |
| **L6** | Draft one slot at a time | Engine |
| | Out-gate: six questions and three mechanical checks before anything ships | The gate |

## Four modes

- **Plan** builds a whole run, end to end, and reads your edits on the way out.
- **Capture** takes in real customer material, tags it with provenance, and upgrades the evidence tier of your barrier diagnosis. **This is the only door real evidence comes through.**
- **Log** records reach and engagement at day 3, 7 and 15. Thirty seconds, no judgement, no advice.
- **Review** reads the log, re-runs the diagnosis and the ratio, and hands you proposals. **It never writes conclusions itself.**

## On the anti-AI-voice discipline

There is a four-layer gate between a draft and shipping: word level, sentence level, rhetorical moves, and concept hygiene. A few of the rules it enforces:

- **Cover the brand name.** If any competitor in your industry could have posted this, it failed. It should be obviously yours.
- **Deep is not distinctive.** Dig far enough into emotion or identity and you always hit a universal truth. That is the most sophisticated form of sounding like everyone else, not an insight. Differentiation comes from the reframe, not from digging deeper.
- **Real memories have offcuts.** If every detail in a piece is busy serving the argument and not one is spare, it was probably invented. And the spare detail has to come from the same source as the load-bearing one, or the rule is free to game.

Numbers that were reasoned rather than measured are labelled as such, everywhere they appear, and stay labelled.

## If you have a second brain vault

If [my-second-brain](https://github.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-second-brain) built your vault, this engine finds it, reads your business wing for brand context, and grows an override layer there: the numbers you calibrate for yourself beat the factory defaults, and it says so when it uses one.

⚠️ **What it scans is context, not evidence.** A locked 100KB brand strategy reads like evidence, quotation marks and all, and in testing produced **zero** confirmed customer barriers. So the first thing it does with a vault is check where the quotes came from.

**It runs fine without a vault.** The vault is a bonus, never a prerequisite.

## What it is not for

- Writing one caption. That does not need a pipeline.
- Paid creative testing. The ratio logic is entirely different; this is organic only.
- Brand strategy itself. This engine consumes brand strategy, it does not produce it.

---

Built by [Saysheji](https://github.com/Say-Sheji-Group-Sdn-Bhd).

## License

MIT. Built and maintained by [Saysheji](https://github.com/Say-Sheji-Group-Sdn-Bhd).

This skill directs an AI agent running on your machine to read and modify your own files. Review what it proposes before approving it, keep backups of anything you care about, and note that everything here is provided as is, without warranty of any kind (see LICENSE).
