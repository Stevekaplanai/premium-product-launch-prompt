# Premium Product Launch Prompt

A [Claude Code](https://claude.com/claude-code) **skill** that runs a complete product-launch playbook anchored on a cited, newsjacked whitepaper — the launch system a solo operator can execute in one working session.

Built and battle-tested on a real launch (a B2B SaaS in a regulated industry, July 2026). Installs as the skill **`skai-product-launch-plus-white-paper`**.

## What it produces

One invocation orchestrates six gated phases and leaves you with a shippable launch package:

| Phase | Deliverable |
|---|---|
| **1 — Research fan-out** | Parallel agents: Hormozi framework mapping, dated current-events research with primary sources, scholarship + prior-art verification for your novelty claim, **live Meta Ad Library competitor teardown** (through your real browser — automated access is blocked, and the skill knows it), and an honesty pass over your own codebase so marketing never outruns reality. |
| **2 — Whitepaper** | A 4,000–5,500-word cited whitepaper structured on the Value Equation, newsjacked to real events, with a hedged, prior-art-checked novelty claim — plus a **branded PDF pipeline** (markdown → print-CSS HTML with your brand fonts embedded → headless Chrome). |
| **3 — Email plan** | Capture mechanism with a **verify-before-CRM gate** (no unverified address ever enters a sending platform) and a 10-email give-heavy nurture sequence with full copy. |
| **4 — Meta ads** | Competitor whitespace report from observed ads (not guesses), a small-budget plan with explicit scale/kill triggers, and an **Andromeda campaign design**: 1 campaign · Advantage+ · 6 customer-journey ad sets · 5 E-E-A-T ads each = 30 distinct ad briefs. |
| **5 — Content** | A 30-day whisper→tease→shout social calendar and ~10 brand seed graphics rendered via an HTML→headless-Chrome pipeline. |
| **6 — Completion** | Absolute-path deliverables table, launch-blocker task list, memory update. |

## Install

Clone straight into your Claude Code skills directory:

**Windows (PowerShell):**
```powershell
git clone https://github.com/stevekaplanai/premium-product-launch-prompt.git "$env:USERPROFILE\.claude\skills\skai-product-launch-plus-white-paper"
```

**macOS / Linux:**
```bash
git clone https://github.com/stevekaplanai/premium-product-launch-prompt.git ~/.claude/skills/skai-product-launch-plus-white-paper
```

Then in any Claude Code session:

```
/skai-product-launch-plus-white-paper launch <your product> — <one-line ICP> — <your novel POV>
```

## The Hormozi layer (bring your own books)

The playbook leans on Alex Hormozi's frameworks — the Value Equation, Grand Slam Offers, the Core Four, lead magnets, Money Models, and the continuity mechanics from the Lost Chapters.

- `references/hormozi-distilled/` ships with this repo: **our own paraphrased framework notes**, one JSON per book, each framework mapped to launch application (whitepaper hooks, email hooks, ad hooks, content hooks). No book text is reproduced.
- `references/hormozi/` is **intentionally empty**. The books are copyrighted — get them from [Acquisition.com](https://www.acquisition.com/) (Hormozi gives most of them away) and drop the PDFs into that folder. The skill reads the distilled notes first and only opens the PDFs when it needs deeper treatment.

## Requirements

- **Claude Code** with the Workflow/agents toolchain (research fan-out) and web search.
- **Google Chrome** installed (the PDF and graphics pipelines drive headless Chrome; scripts in `references/pipelines/` show the pattern — adapt the font/Chrome paths to your machine).
- **Claude-in-Chrome extension** for the live Meta Ad Library competitor sweep (Meta 403-blocks every automated client; your logged-in browser is the only reliable path).
- Optional, for the email phase to go live: an email-verification API (Hunter.io or similar) and your CRM/ESP of choice.

## What makes it different

- **Newsjacked, not evergreen** — the whitepaper opens on your industry's real calendar, with dated, sourced events.
- **Prior-art-checked novelty** — the skill forces ≥6 differently-phrased searches and a hedged claim that names the nearest adjacent work, so your "first ever" survives contact with a skeptic.
- **Honesty-bounded marketing** — a research agent reads your actual code and produces a binding CAN-claim / MUST-NOT-claim list before a single asset is written.
- **Failure modes included** — the skill documents the expensive lessons (Meta's bot wall, font-file identity traps, agent-dispatch pitfalls) so they only get paid for once.

## License

MIT for everything in this repository. Alex Hormozi's books are **not** included and are not licensed by this project — the distilled notes are original paraphrase and application commentary.
