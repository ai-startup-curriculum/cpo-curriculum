# Founding CPO / Head of Product — Job Requirements

Snapshot of what the 2026 market is asking for, mapped to existing coverage.

- **Sampled:** 59 postings observed 2026-09-02 → 2026-12-01, across Y Combinator
  Work at a Startup, Ashby, Greenhouse, Lever, Techstars, Built In,
  Dynamite Jobs, startup.jobs, Wellfound, YC companies, SERP-mirrored
  postings, and the November 2026 Ask HN "Who is hiring?" thread.
- **Title mix (fragmented on purpose):** Founding CPO, Founding Product Manager,
  Founding Product Lead, Head of Product (early-stage), VP Product (startup),
  Chief Product Officer (early-stage), Chief Product & Technology Officer,
  "Head of Product, AI / Applied AI," and "Agent Product Manager."
- **Vertical mix:** AI-native / agentic ~50 %, vertical SaaS ~14 %,
  fintech / payments / onchain ~17 %, health / bio / clinical ~17 %,
  devtools / infra / data ~8 %, plus consumer, cyber, crypto trading,
  logistics, industrial AI, GovTech, hospitality SaaS, EdTech.
- **Stage mix:** pre-seed / seed ~44 %, Series A ~31 %, Series B+ ~25 %.
- **Machine copy:** [.aicg/job-requirements.json](.aicg/job-requirements.json).

## Headline for this cycle

No material shift versus 2026-11. **All twenty requirement themes drift
within ±0.07** of the prior cycle, and every theme at or above the 0.30
evidence threshold is already either covered by an authored module
(mod-001, mod-004, mod-005), mapped to a declared-but-not-yet-authored
module (mod-002, mod-003, mod-006, mod-007), or owned at a lower role
level per the ownership rule.

The watch-list is still empty:

- **Theme-02 (AI/LLM-native PM)** climbs to 0.80 (0.74 → 0.80) on an
  AI-native-concentrated new sample, but the mod-008 escalation requires
  BOTH (a) frequency ≥ 0.60 **AND** (b) fold-in has not absorbed demand.
  (a) is strongly met; (b) remains demonstrably false — mod-004
  lecture-05 + exercise-05 cover agentic UX iteration, and mod-005
  lecture-06 / lecture-07 / exercise-04 / exercise-05 cover eval-driven
  decisions, cost/latency/quality Pareto, and governance-eval dimensions.
  No escalation.
- **Theme-19 (AI governance as a product surface)** drops to 0.36 (0.40
  → 0.36), so the watch AND-clause now fails on the frequency floor as
  well as the authoring clause. No escalation.

The sharpest new signal this cycle is **PM personally using AI
coding/agent tools as execution leverage** — Lightning Labs "daily,
hands-on use of Claude Code, Codex, or Cursor," SiteMinder "you
personally use AI to turn ideas into working prototypes," GovEagle
"build with Claude Code, Cursor, or similar, and you know where not to
trust them," Cozmo AI "power user of AI tools — move at a pace that
unsettles people," Jungle Scout "use AI extensively to research,
analyze, experiment, and prototype," plus carry-overs from Sava Trust,
Meraki Labs, Ekho, Lemrock, Harper, Thoughtly, Citizen, Keenable, and
Kamiwaza. This is a sharpened version of the 2026-11 "principal-IC Head
of Product using AI agents as execution leverage" candidate (then 0.09);
it rises to 0.24 across the 59-posting sample — still below the 0.30
evidence threshold, and semantically absorbed by theme-02 (AI/LLM-native
product intuition) and theme-04 (technical fluency). If it crosses 0.30
next cycle, it becomes a **mod-007 exercise variant** ("PM-as-builder
operating model" or "leverage-via-agents operating model"), **not** a
new module.

Vertical-SME depth (theme-10) continues to intensify (0.57 → 0.63)
across regulated verticals — Lightning (Bitcoin/Lightning ecosystem),
Pearl (healthcare RCM + EHR integrations), Guidewheel (manufacturing
floor), Magnus Veracross (K-12 SIS), GovEagle (U.S. export-controlled
government data), Nacre (AI/ML healthcare), Asha Health (medical
practices), Cozmo AI (claims operations), Aurelian (9-1-1 call centers)
— but remains explicitly **not curriculum-teachable at level 35** per
prior-cycle decision and the ownership rule.

Delta: **zero additions.** See
[.aicg/curriculum-plan-delta.json](.aicg/curriculum-plan-delta.json).

## Ownership rule reminder

If a requirement genuinely belongs to more than one role, primary coverage
goes to the **lowest-level role** where it is required. Higher-level roles
link to that owner unless they need extra depth, architecture context, or
leadership framing. Levels used below:

- 10 Startup Foundations · 20 Founder / CEO · 25 Co-Founder / CTO
- 30 Startup Product & GTM · **35 Founding CPO / Head of Product (this repo)**
- 40 Startup Finance & Fundraising · 50 Startup Operations & Governance
- 60 Startup Exit & Endgame

## Requirement themes → coverage

| # | Theme | Freq (now) | Δ vs 2026-11 | Primary owner | Coverage |
|---|---|---:|---:|---|---|
| 1 | 0 → 1 discovery and shipping | 42/59 (71 %) | −0.03 | this repo (level 35) | Discovery half covered by [mod-001](lessons/mod-001-customer-discovery-to-pmf/README.md); shipping half covered by authored [mod-004](lessons/mod-004-discovery-delivery-cadence/README.md). |
| 2 | AI/LLM-native product intuition (model capabilities, evals, agentic UX, MCP, cost/latency) | 47/59 (80 %) | +0.06 | this repo (level 35) | **Covered.** Rose on an AI-native-concentrated new sample. mod-008 escalation still fails on clause (b): [mod-004 lecture-05](lessons/mod-004-discovery-delivery-cadence/lectures/05-agentic-ux-iteration-loops.md), [mod-004 exercise-05](lessons/mod-004-discovery-delivery-cadence/exercises/exercise-05-agentic-ux-iteration-loop-drill.md), [mod-005 lecture-06](lessons/mod-005-metrics-experimentation-and-ai-evals/lectures/06-eval-driven-decisions-for-llm-products.md), [mod-005 lecture-07](lessons/mod-005-metrics-experimentation-and-ai-evals/lectures/07-cost-latency-quality-pareto.md), [mod-005 exercise-04](lessons/mod-005-metrics-experimentation-and-ai-evals/exercises/exercise-04-llm-eval-suite-authoring-for-one-agent.md), [mod-005 exercise-05](lessons/mod-005-metrics-experimentation-and-ai-evals/exercises/exercise-05-cost-latency-quality-pareto-drill.md). |
| 3 | Direct partnership with technical CEO / founding-team dynamics | 28/59 (47 %) | −0.02 | this repo (level 35) | Declared pillar *working with founders, eng, and GTM* ([mod-007](lessons/mod-007-working-with-founders-eng-and-gtm), planned). Lightning Labs "reports to CEO," Asha Health "work directly with CEO, CTO, CMO every day," Aurelian "first product manager, partnering with founders" continue the Day-1 constraint pattern. |
| 4 | Technical fluency (read code, reason about architecture / API / infra) | 36/59 (61 %) | +0.06 | this repo (level 35) | Sub-topic of declared [mod-007](lessons/mod-007-working-with-founders-eng-and-gtm). Rise tracks "PM can read code / previously an engineer / builds with Claude Code" framings — GovEagle, Asha Health, Solo, Cozmo AI, Aurelian, Magnus Veracross, Jungle Scout. Links to [cto-curriculum](https://github.com/ai-startup-curriculum/cto-curriculum) for architectural depth. |
| 5 | Customer discovery cadence (live conversations, on-site pods) | 31/59 (53 %) | −0.02 | this repo (level 35) | **Fully covered** by [mod-001](lessons/mod-001-customer-discovery-to-pmf/README.md) — lectures 1-2, Exercise B, Lab. GovEagle, Aurelian, Jungle Scout, Guidewheel reinforce the posture. |
| 6 | Ambiguity tolerance / self-directed structure-building | 28/59 (47 %) | −0.06 | [startup-foundations](https://github.com/ai-startup-curriculum/startup-foundations) (level 10) | Trait-level competency owned at the lowest level. Slight drop. Cozmo AI and Aurelian continue the pattern. |
| 7 | Roadmap / prioritization / operating rigor (90–180 day plans) | 38/59 (64 %) | −0.06 | this repo (level 35) | Declared pillars *opportunity assessment & prioritization* ([mod-002](lessons/mod-002-opportunity-assessment-and-prioritization)) and *roadmap and outcomes vs. output* ([mod-003](lessons/mod-003-roadmap-outcomes-and-strategy)). Lightning, Pearl, Magnus Veracross, Jungle Scout extend the kill-list discipline the mod-002 author must emphasize. |
| 8 | Cross-functional influence (sales / CS / GTM without direct authority) | 37/59 (63 %) | −0.05 | this repo (level 35) | Declared [mod-007](lessons/mod-007-working-with-founders-eng-and-gtm). Magnus Veracross "connective tissue between engineering, executive sponsors, and other product teams," Cozmo AI "executives and dispatchers in the same afternoon," Jungle Scout "multiplier of strong teams" are the strongest new examples. Links to [product & GTM](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum). |
| 9 | Metric definition & analytics rigor (funnel, activation, retention, cohort) | 25/59 (42 %) | −0.07 | this repo (level 35) | **Covered** by authored [mod-005](lessons/mod-005-metrics-experimentation-and-ai-evals) — exercise-01, exercise-02, exercise-03, exercise-06. Guidewheel, Jungle Scout, Solo, GovEagle preserve the baseline. |
| 10 | Vertical / domain expertise | 37/59 (63 %) | +0.06 | — | Candidate-supplied; **not curriculum-teachable at level 35.** Continues to intensify across regulated verticals. Flag for VERSIONS.md narrative. |
| 11 | Design taste / IC design work (Figma, microcopy, ship weekly) | 14/59 (24 %) | −0.04 | this repo (level 35) | Below 0.30 threshold but **covered** by authored [mod-004 exercise-04](lessons/mod-004-discovery-delivery-cadence/exercises/exercise-04-figma-mockup-and-microcopy-drill.md) and [lecture-04](lessons/mod-004-discovery-delivery-cadence/lectures/04-own-the-pixel-figma-and-microcopy.md). |
| 12 | Ship-velocity + weekly cadence | 23/59 (39 %) | −0.01 | this repo (level 35) | **Covered** by authored [mod-004 exercise-06](lessons/mod-004-discovery-delivery-cadence/exercises/exercise-06-ship-velocity-anti-pattern-diagnosis.md). Solo "move uncomfortably fast," Asha Health "6-day work week," Cozmo AI "pace that unsettles people" continue the pattern. |
| 13 | Growth / PLG loops, pricing & packaging | 12/59 (20 %) | −0.06 | [product & GTM](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) (level 30) | Further below threshold. CPO-specific slice sits in declared [mod-006](lessons/mod-006-pricing-packaging-and-monetization) *pricing & packaging as product* pillar. |
| 14 | Building / hiring the product team | 17/59 (29 %) | −0.05 | [operations & governance](https://github.com/ai-startup-curriculum/startup-operations-governance-curriculum) (level 50) | Dropped just below threshold (new YC-seed sample skews toward first-PM IC work). Hiring craft primary at level 50 per ownership rule; CPO-specific "first product hire" interviewing patterns remain a candidate exercise for [mod-007](lessons/mod-007-working-with-founders-eng-and-gtm) if frequency climbs back. |
| 15 | Enterprise / regulated buyer sophistication | 25/59 (42 %) | −0.03 | [product & GTM](https://github.com/ai-startup-curriculum/startup-product-gtm-curriculum) (level 30) | Flat high. Pearl, GovEagle (export-controlled), Guidewheel, Jungle Scout, Magnus extend the prior set. Enterprise selling motion owned at level 30; regulated-buyer *product* patterns overlap theme #19 and sit in mod-005 scope. |
| 16 | Platform / API-first / multi-surface product strategy | 17/59 (29 %) | +0.01 | this repo (level 35) | Just below 0.30 this cycle. Already in-scope for [mod-002](lessons/mod-002-opportunity-assessment-and-prioritization) exercise-03 `multi-surface-ranking-drill` and [mod-003](lessons/mod-003-roadmap-outcomes-and-strategy). |
| 17 | Founder background (prior 0 → 1) | 10/59 (17 %) | −0.02 | [founder-ceo](https://github.com/ai-startup-curriculum/founder-ceo-curriculum) (level 20) | Trait / experience signal; not a level-35 curriculum item. |
| 18 | Board reporting / fundraising narrative | 8/59 (14 %) | −0.03 | [finance & fundraising](https://github.com/ai-startup-curriculum/startup-finance-fundraising-curriculum) (level 40) | Below threshold; primary owner at level 40. |
| 19 | **AI governance / model behavior as a product surface** — hallucination boundaries, prompt-injection defense, auditability, data residency, policy on training on customer data, trustworthy-AI decision boundaries | 21/59 (36 %) | −0.04 | this repo (level 35) | **Covered — watch condition not triggered.** The AND-clause now fails on clause (a) too: frequency has dropped below the 0.40 floor. mod-005 still ships explicit governance-eval content (safety/refusal and prompt injection as named dimensions in [exercise-04](lessons/mod-005-metrics-experimentation-and-ai-evals/exercises/exercise-04-llm-eval-suite-authoring-for-one-agent.md); hallucination-rate in [lecture-06](lessons/mod-005-metrics-experimentation-and-ai-evals/lectures/06-eval-driven-decisions-for-llm-products.md); safety-pass-rate as a Pareto floor in [lecture-07](lessons/mod-005-metrics-experimentation-and-ai-evals/lectures/07-cost-latency-quality-pareto.md); trust/safety guardrails as input metrics in [lecture-01](lessons/mod-005-metrics-experimentation-and-ai-evals/lectures/01-north-star-and-input-metric-taxonomy.md)). Data-residency and audit-logs are handled as enterprise-sale gates in [mod-002 exercise-02](lessons/mod-002-opportunity-assessment-and-prioritization/exercises/exercise-02-rice-vs-wsjf-vs-kano-scheme-choice-drill.md) and [mod-006 exercise-01](lessons/mod-006-pricing-packaging-and-monetization/exercises/exercise-01-monetization-model-authoring-for-one-product.md). See [external resources](#external-resources) for depth. <!-- needs-research: next cycle, verify whether postings begin demanding data-residency as a product *promise* (not a sales gate) or policy-on-training-on-customer-data as a product *control* (not a legal clause) — those would be out-of-scope for current coverage --> |
| 20 | **Agent-orchestration / multi-agent product strategy** — owning agentic-workflow quality, agent-vs-human handoff, agent reliability as a product surface | 25/59 (42 %) | +0.02 | this repo (level 35) | **Covered.** Continues to rise (0.33 → 0.40 → 0.42). Authored [mod-004 exercise-05](lessons/mod-004-discovery-delivery-cadence/exercises/exercise-05-agentic-ux-iteration-loop-drill.md) and [lecture-05](lessons/mod-004-discovery-delivery-cadence/lectures/05-agentic-ux-iteration-loops.md) cover it. Lightning Labs ("agentic commerce and payments"), SiteMinder ("agentic workflows"), Magnus Veracross ("agentic AI platform"), Cozmo AI ("Agent Product Manager"), Aurelian ("AI voice agents for 9-1-1"), ROE (AI-native enterprise) are the strongest new examples. Also folds into mod-007's AI-system-architecture read-through. |

## Candidate theme below threshold

**PM-as-builder / personal AI tool fluency.** Fourteen postings this
cycle ask the PM to *personally* use AI coding/agent tools (Claude Code,
Codex, Cursor, v0, Lovable) as daily execution leverage to prototype,
research, and move the roadmap faster: Lightning Labs ("daily, hands-on
use of Claude Code, Codex, or Cursor"), SiteMinder ("you personally use
AI to turn ideas into working prototypes"), GovEagle ("build with Claude
Code, Cursor, or similar, and you know where not to trust them"), Cozmo
AI ("power user of AI tools"), Jungle Scout ("use AI extensively to
research, analyze, experiment, and prototype"), plus carry-overs Sava
Trust, Meraki Labs, Thoughtly, Ekho, Lemrock, Harper, Citizen, Keenable,
and Kamiwaza. At 0.24 frequency this is still below the 0.30 evidence
threshold. It is the sharpened form of the 2026-11 "principal-IC Head
of Product using AI agents as execution leverage" candidate (then 0.09),
rising because the posting language has shifted from "manage AI-agent
systems instead of a PM team" to "the PM is a builder who uses AI tools
daily." The signal is semantically absorbed by theme-02 (AI/LLM-native
product intuition) and theme-04 (technical fluency); if frequency
crosses 0.30 next cycle, absorbable as a mod-007 exercise variant
("PM-as-builder operating model"), **not** a new module.

## What is *not* changing this cycle

Every theme with frequency ≥ 0.30 is now either (a) **covered by
authored modules** (mod-001, mod-004, mod-005), (b) mapped to a
**declared-but-not-yet-authored module** (mod-002, mod-003, mod-006,
mod-007) listed in [CURRICULUM.md](CURRICULUM.md#modules), or (c) **owned
at a lower level** per the ownership rule. The watch-list is still empty:

- Theme-02 (AI-native PM) — still absorbed by authored mod-004 and
  mod-005; no mod-008 escalation even at 0.80 frequency.
- Theme-19 (AI governance as a product surface) — frequency has dropped
  to 0.36, so the AND-clause now fails on the frequency floor as well.

Vertical-SME depth (theme #10, 63 %) and enterprise/regulated buyer
sophistication (theme #15, 42 %) remain high but neither is
curriculum-teachable at level 35 as general content — both remain
candidate-supplied or owned at level 30.

Delta: **zero additions.** See
[.aicg/curriculum-plan-delta.json](.aicg/curriculum-plan-delta.json).

## External resources

For requirements that are owned by other repos or that need depth beyond
the level-35 scope, learners can consult the following:

**AI-native product management (theme #2)**

- Hamel Husain, "Your AI Product Needs Evals," 2024 —
  [hamel.dev/blog/posts/evals](https://hamel.dev/blog/posts/evals/)
- Anthropic, "Model Context Protocol" specification —
  [modelcontextprotocol.io](https://modelcontextprotocol.io/)
- Simon Willison, prompt-engineering writing index —
  [simonwillison.net/tags/prompt-engineering](https://simonwillison.net/tags/prompt-engineering/)
- Chip Huyen, *AI Engineering* (O'Reilly, 2025) — Chs. 3–5 on evaluation
  and cost/latency trade-offs as product decisions.

**AI governance as a product surface (theme #19)**

- Anthropic, "Responsible Scaling Policy" —
  [anthropic.com/rsp](https://www.anthropic.com/rsp)
- NIST AI Risk Management Framework (AI 100-1) —
  [nist.gov/itl/ai-risk-management-framework](https://nist.gov/itl/ai-risk-management-framework)
- OWASP Top 10 for LLM Applications —
  [owasp.org/www-project-top-10-for-large-language-model-applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- Simon Willison, prompt-injection writing index —
  [simonwillison.net/tags/prompt-injection](https://simonwillison.net/tags/prompt-injection/)

**Design taste at early stage (theme #11)**

- Ryan Singer, *Shape Up* (Basecamp) —
  [basecamp.com/shapeup](https://basecamp.com/shapeup)
- Julie Zhuo, *The Making of a Manager*, Portfolio, 2019.
- First Round Review, "Behind the Design" series —
  [review.firstround.com](https://review.firstround.com/).

## Sampled postings

Full posting list — with employer, title, URL, date, location, stage, and
extracted requirements — is in
[.aicg/job-requirements.json](.aicg/job-requirements.json) under the
`postings` array. A short selection, biased toward this cycle's net-new
15 postings and the strongest signal-carriers:

- Lightning Labs — Head of Product —
  [ashbyhq.com/lightning](https://jobs.ashbyhq.com/lightning/a16f8e91-345b-41f5-9892-9acea1e7c974)
- Clera — Founding Head of Product —
  [dreamworkhq.com/clera](https://www.dreamworkhq.com/job/4b5194ba-cc27-4bea-892a-6861cd7815f7)
- SiteMinder — VP Product (AI) —
  [freehire.me/siteminder](https://freehire.me/jobs/vp-product-siteminder-4c5ubodj)
- Pearl Talent (seed healthcare payments) — Remote Head of Product —
  [freehire.me/pearl](https://freehire.me/jobs/remote-head-of-product-pearl-7djyevqb)
- Magnus Veracross — VP of Product, Platform Architecture —
  [freehire.me/magnus-veracross](https://freehire.me/jobs/vp-of-product-platform-architecture-magnus-veracross-kjcdgjvu)
- Guidewheel — VP of Product —
  [remotedxb.com/guidewheel](https://www.remotedxb.com/job/vp-of-product-guidewheel--3701458)
- Jungle Scout — Head of Product —
  [workfinds.app/jungle-scout](https://workfinds.app/jobs/head-of-product-jungle-scout-0cabae336410541464749317f2bd698d)
- GovEagle — Founding Product Manager —
  [ycombinator.com/goveagle](https://www.ycombinator.com/companies/goveagle/jobs/vs0BUod-founding-product-manager)
- Solo — Head of Product —
  [ycombinator.com/solo](https://www.ycombinator.com/companies/solo/jobs/PbgLt6Y-head-of-product)
- ROE — Head of Product Management —
  [ycombinator.com/roe](https://www.ycombinator.com/companies/roe/jobs/6dFKkIl-head-of-product-management)
- Asha Health — Head of Product, AI —
  [ycombinator.com/asha-health](https://www.ycombinator.com/companies/asha-health/jobs/Qd1IZWf-head-of-product-ai)
- Cozmo AI — Agent Product Manager —
  [ycombinator.com/cozmo-ai](https://www.ycombinator.com/companies/cozmo-ai/jobs/sgwDFZc-agent-product-manager)
- Aurelian — Founding Product Manager —
  [ycombinator.com/aurelian](https://www.ycombinator.com/companies/aurelian/jobs/Hzna1vE-founding-product-manager)
- Nacre Capital — Head of Product —
  [remoteitjobs.app/nacre-capital](https://www.remoteitjobs.app/job/nacre-capital-head-of-product-remote)
- Circana — VP Product Ops, UX Leader —
  [freehire.me/circana](https://freehire.me/jobs/vp-product-ops-ux-leader-circana-fkvhamgf)
- Citizen — Head of Product, Applied AI (carry-over) —
  [ashbyhq.com/Citizen](https://jobs.ashbyhq.com/Citizen/ec0690d5-be5e-4e8b-be78-d832f166b242)
- Keenable.ai — Head of Product (Founding) (carry-over) —
  [ashbyhq.com/keenable](https://jobs.ashbyhq.com/keenable/30b1eefb-9288-4d9e-8bad-876c78215152)
- Sentient Foundation — Head of Product (carry-over) —
  [ashbyhq.com/sentient-foundation](https://jobs.ashbyhq.com/sentient-foundation/d95ac1b9-8a1a-4a7a-9997-ff9a3b957e0e)
- Mesh — Founding Product Manager, Agentic Commerce (carry-over) —
  [greenhouse.io/mesh](https://job-boards.greenhouse.io/mesh/jobs/5425730008)
- Sava Trust Company — Founding Product Manager (carry-over) —
  [ycombinator.com/sava-trust-company](https://www.ycombinator.com/companies/sava-trust-company/jobs/mFu7om9-founding-product-manager)
- Turquoise Health — Founding Product Manager, Life Sciences (carry-over) —
  [ashbyhq.com/turquoise](https://jobs.ashbyhq.com/turquoise-health/f7183632-4e65-4e1a-9d82-8d62cfc5eee3)
- Manta Cares — Head of Product (carry-over) —
  [ashbyhq.com/mantacares](https://jobs.ashbyhq.com/mantacares/81f1944d-3878-41e7-ac87-61813c4a9661)
- Harper — Founding Product Manager (carry-over) —
  [workatastartup.com/88615](https://www.workatastartup.com/jobs/88615)

---

<!-- aicg:maintained-by -->
Maintained by [VeriSwarm.ai](https://veriswarm.ai)
