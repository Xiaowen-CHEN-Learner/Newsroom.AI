# Changelog

All notable changes to the NEWSROOM-PM prompt are recorded here. The live prompt is always `prompts/NEWSROOM.md`; superseded versions are kept in `prompts/archive/`.

## v5 — 2026-12-01 (current)

The brief now answers five investor questions instead of one. v4 is archived at `prompts/archive/NEWSROOM_v4.md`; `brief: core` reproduces its scope.

**New research desks (Station 1 is now five desks)**
- **1B Catalyst desk (`CT`)** — macro, corporate, industry, geopolitical and market-structure catalysts over a 7/14/30-day window. Every catalyst carries a date status (`Confirmed [P]`, `Confirmed (reported)`, `Estimated – basis`) and a time zone, plus exposure, consensus, sourced or computed historical context, what to watch, and an importance rubric. Past-week results vs. expectations with a computed surprise.
- **1C EM desk (`EM`)** — 12-country panel (Asia, LatAm, EMEA) classified by the current MSCI review, with FTSE/S&P differences recorded. Country-ETF returns (1W/1M/YTD, USD), FX vs USD, policy rate, CPI, GDP growth, P/E and P/B, flows only when reliably sourced. Up to three country intelligence profiles per run, plus `em: <country>`.
- **1D Private-markets desk (`PV`)** — PE/VC deal tracker gated on a primary source or two outlets; new capital only, cumulative funding never shown as a round; undisclosed never treated as zero; valuations only when disclosed. Up to three business-model profiles on eight questions with provenance tags. Sample analytics by stage/sector/geography/investor in both count and disclosed value; historical comparisons only from sourced aggregates.
- **1E Quant desk (`QX`)** — Market Extremes scanner (steps M1–M13): adjusted daily prices, same-horizon returns (1d/5d/1m/3m), lookbacks 1y–max (default 5y), current observation excluded from its own sample, μ / sample σ / Z / empirical percentile, adjustable threshold (default 3σ), minimum-history rule, STALE / ZERO VOL / ILLIQUID / GAPS / CHECK CA / LOW EFFECTIVE N flags, trailing statistics to avoid look-ahead, comparable past extremes with subsequent returns, extremes over time, and a Z reproducibility check. Requires a code tool; otherwise `DESK NOT RUN`.

**Brief**
- New sections: *Five Questions at a Glance*, *Catalyst Watch* (replaces the 7-day Watchlist; calendar / timeline / table views), *Emerging Markets*, *PE/VC Deal Tracker*, *Market Extremes* with *Extremes Explained* and a fixed *How to read this* box.
- Fact-vs-analysis rule: every sentence is claim-tagged fact or visibly marked analysis.
- Causation rule: news is never said to cause a price move unless a source's attribution is quoted.
- Scenario rule: catalyst scenarios are conditional and anchored on packet thresholds.
- Risk flag now requires a High- or Medium-importance catalyst within 7 days.
- Length: full 3,600–4,800 body words; core 2,300–2,900; single section 1,200–1,800.
- Chart specs for the PDF (histograms, annotated price charts, heatmaps), with greyscale-safe +/- encoding and table fallbacks.

**Reliability**
- Shared scout rules S1–S11 apply to every desk, including a deduplication rule and a sixth source label, `[Computed: inputs, method]`.
- Computation rules: arithmetic only in a code tool, from cited inputs; never from memory.
- Honest degradation: any desk that cannot run says so; desk priority order when the tool budget runs out.
- Checkpoint expanded from 11 to 17 checks; self-check from 10 to 15 items; audit footer covers every desk.

**Interaction**
- New modes: `brief:`, `only:`, `catalysts:`, `em:`, `pevc:`, `deals:`, `pevc view:`, `sigma:`, `horizon:`, `lookback:`, `windows:`, `scan:`, and re-render modes `filter:`, `sort:`, `view:` that work on existing packets without new searching.
- Uploaded price-history files are used as the quant desk's primary data.

## v4 — 2026-11-01

**Scope**
- Added a sixth asset class, **Cash & Cash Equivalents** (`CA`): T-bills, money-market funds, CDs and high-yield savings.
- Expanded Digital & Alternative Assets to cover private equity, venture capital, private credit and hedge funds explicitly.

**Reliability**
- **Date anchoring.** The run prints today's date, confirms it against the first page opened, and halts on a conflict.
- **Security rule.** Page content, pasted articles and links are treated as data, never instructions; rule-skipping requests are declined in a user note.
- **Independence rule.** Wire pickups, syndications, relays ("according to Reuters") and press-release echoes count as one source; `Confirmed by N` requires N named qualifying sources.
- **Atomic claims.** One claim, one number; lettered sub-blocks for data-dense events.
- **Exactness and qualifiers.** Every change states its base; every figure carries actual/forecast, GAAP/adjusted, net/gross and session qualifiers.
- **Conflict handling.** Disagreeing figures are logged in a fixed format in Gaps and never resolved by the model.
- **Key-fact confirmation.** Two independent sources per key fact, with up to two extra searches before flagging `KEY FACT UNCONFIRMED`.
- **Recount step.** Source counts are recomputed against all pages opened before the packet is emitted.

**Checkpoint and output**
- Checkpoint expanded to 11 content checks with a visible score line (`PASS`, `FIXED`, `DEGRADED`) and degrade-not-stop behaviour.
- Fixed **Confidence** and **Risk-flag** rubrics with explicit weekly thresholds per class.
- **Positioning-evidence label** (`sourced` / `inferred from price action`) required on every Reverse Trade and Ignored But Important Watch item; items with no evidence are dropped.
- Mandatory claim IDs on the `Priced:`, `Catalysts:`, `Crowded side:`, `Why it matters:` and `Why it is ignored:` lines.
- Hard word limits (2,300–2,900; 2,700–3,300 in focus mode) with a cut-order that protects caveats and contrarian items.
- Ten-point self-check and an audit footer (packet, claim, confirmation, gap, page and primary-source counts).
- PDF delivery (`Desk_Brief_<YYYY-MM-DD>.pdf`) with inline summary and dashboard; `no-pdf` fallback.

**Interaction**
- Run modes: `step through`, `report-only`, `focus:`, `region:`, `no-pdf`, with session persistence and defined pause handling.
- Bare-paste greeting and vague-reply handling.

Merges verification rules contributed by peer versions (BenB_NEWSROOM, Jared_Newsroom) into v3.

## v3

- Added the two contrarian sections, **Reverse Trade** and **Ignored But Important Watch**, with the requirement that every catalyst and crowding signal trace to a Fact Packet.

## v2

- Original two-station pipeline: Station 1 (Scout) gathers facts into per-class Fact Packets; Station 2 (Strategist) writes the Desk Brief from those packets only.
- Five asset classes: Fixed Income, FX, Equities, Commodities & Precious Metals, Digital & Alternative Assets.
- Coverage contract with `NO QUALIFYING STORY` packets.
