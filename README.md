# National Security Simulation · Portfolio V12

An NSC principals-level simulation of U.S. decision-making during the 2025–2026 Houthi Red Sea crisis and the 2026 Iran War. Eight interactive tools — all running client-side, all designed to stand on their own as serious analytical products.

**Live site:** https://sacandaga.github.io/Coding-Practice-2/

---

## New in V12

Three tools that push well past conventional simulation dashboards.

### [`orbital-theater.html`](./orbital-theater.html) — 3D Orbital Theater
A fully 3D Earth rendered with **Three.js r128** and custom **GLSL shaders**. Continents are generated procedurally from layered 3D value noise in the fragment shader — no texture dependencies, zero external assets. Day/night terminator moves with a simulated sun position. Ten satellites propagate across three constellations (LEO ISR, MEO GPS, GEO SBIRS) using real Keplerian circular-orbit math. Sensor cones project from each satellite toward the surface; theater assets rise as pulsing beacons. Scrub a 24-hour time window to watch revisit geometry evolve. Trigger a ballistic arc between any two points.

**Technical:** Three.js r128 · custom vertex/fragment shaders · Keplerian orbital propagation (`n = √(μ/a³)`) · great-circle ballistic arcs with parabolic apex · raycasting for click-selection · custom touch + mouse controls (no OrbitControls dependency).

### [`principals-chamber.html`](./principals-chamber.html) — NSC Deliberation Engine
Type a decision scenario; six NSC principals — POTUS, SecState, SecDef, NSA, CJCS, DCI — deliberate across three rounds. Each principal has a 5-dimensional utility function over escalation, cost, legitimacy, coalition, and domestic risk. Positions are generated from utility-ranked options combined with voice-specific rhetoric templates (~150 per voice). Round 1: opening positions. Round 2: cross-table responses with drift. Round 3: closing votes + POTUS synthesis. Live vote tally updates per turn; typewriter delivery with punctuation pauses makes it feel deliberative rather than scripted.

**Technical:** utility-weighted option scoring · voice-specific template composition · scenario-type detection via keyword matching · async typewriter with inline HTML tag preservation · convergent voting with probabilistic reranking.

### [`causal-cascade.html`](./causal-cascade.html) — Bayesian Causal Network
Eighteen binary nodes across four levels — roots (strategic choices), direct effects, propagated effects, and endstates. Each non-root node has a logistic-regression conditional probability table `P(node=T | parents) = σ(α + Σ wᵢ · parentᵢ)`. Three modes: **Observe** (marginal), **Intervene** (Pearl's do-operator; clamping severs incoming edges), **Counterfactual** (locks baseline, computes Δpp per node after intervention). Sensitivity panel: for any selected node, shows P(target) change when every other node is clamped TRUE vs FALSE — a direct measure of causal leverage. Forward Monte Carlo sampling in topological order; 120 samples per inference typically runs in ~5 ms.

**Technical:** topological sort · Monte Carlo forward sampling · logistic CPT compilation · Pearl's do-operator (clamp + sever) · counterfactual Δ · per-node sensitivity via paired intervention · custom SVG force-layout rendering with animated edges.

---

## Analysis toolkit

### [`index.html`](./index.html) — Portfolio hub
Landing page with ambient particle field, command palette (`⌘K`), live UTC clock, rolling intelligence ticker, and full tool navigation.

### [`intel-workbench.html`](./intel-workbench.html) — Quantitative workbench
Monte Carlo simulation over 8 weeks, 10,000 trials per run, Box–Muller normal draws, Mulberry32 seeded RNG. Fan charts with p10 / p25 / p50 / p75 / p90 envelopes for oil, cost, escalation, casualties. Bayesian prediction updater using log-odds and per-evidence likelihood ratios, piped from a simulated OSINT feed. Tornado sensitivity varies each parameter ±0.2. Probability-mass scenario tree.

### [`war-room.html`](./war-room.html) — Agent-based war game
Turn-based strategic simulator; U.S. principal plays against five AI actors (Iran, Houthis, Hezbollah, Israel, Saudi Arabia) with utility functions and risk tolerance. Ten-week campaign, twelve action cards. Seeded RNG — every run has a shareable URL. Endstate scored against historical analogs (Praying Mantis, Rough Rider baseline, Tanker War, Desert Fox, Lebanon 1983).

### [`weapons-explorer.html`](./weapons-explorer.html) — Strike planner
Twelve platforms × eighteen target classes. Damage expectancy from CEP-to-lethal-radius ratio modulated by hardening; penetrators boosted against hardened targets. Greedy knapsack optimizer enumerates all target × platform × round-count assignments, sorts by value-per-dollar, assigns under budget constraint. Pareto frontier across 49 budget levels with non-dominated-solution detection.

### [`theater-map.html`](./theater-map.html) — 2D interactive theater map
Pan-and-zoom SVG of the Red Sea → Gulf → Iran theater. Thirteen toggleable layers including ISR coverage footprints projected from each U.S. sensor, revisit-time heatmap colored by footprint overlap, time-distance rings at 1/6/24 hr from every asset. 20+ clickable markers with intel panels.

### [`escalation-simulator.html`](./escalation-simulator.html) — Game-theoretic ladder
Ten-rung escalation ladder with hand-designed two-player payoff matrices per rung. Pure-strategy Nash equilibrium solver highlights stable cells; click any cell to see the adversary's best response, predicted realized payoff, and off-equilibrium cost vs the NE benchmark. Historical-analog endstate assignment (Cuban Missile Crisis, July 1914, Praying Mantis, Beirut 1983, Tanker War).

---

## Design system

All tools share a Palantir-ish analytical aesthetic:

- **Palette:** deep blue-slate surfaces (`#06090E` → `#1C2434`), electric-cyan accent (`#6DD9FF`), soft coral / mint / violet semantic colors
- **Typography:** Instrument Serif for display, Inter for UI, JetBrains Mono for data
- **Radii:** 6 / 10 / 14 / 20 px
- **Chrome:** glass-blur command bars, subtle shadows, no classified-stamp chrome

Not a military-ops-center aesthetic. An analytical-product aesthetic.

---

## Technology

- **No framework.** Every tool is a single HTML file with inline CSS and JavaScript.
- **Minimal dependencies.** Only Google Fonts (runtime) and, for the 3D tool, Three.js r128 from Cloudflare CDN.
- **All client-side.** Nothing transmitted. All calculations run in-browser.
- **No build step.** Push HTML to GitHub Pages; done.

---

## Deploying

This is a static site. Push the files and enable GitHub Pages:

1. Settings → Pages
2. Source: `Deploy from a branch`, branch: `main`, folder: `/ (root)`
3. Save

Site goes live at `https://<username>.github.io/<repo>/` within a minute.

To run locally:

```bash
python3 -m http.server 8000
# or
npx serve
```

---

## Models &amp; methodology

All models are transparent and documented in source:

- **Monte Carlo:** Mulberry32 seeded RNG; Box–Muller for normal draws
- **Bayesian updater:** log-odds form, `log(posterior / (1 − posterior)) = log(prior / (1 − prior)) + Σ log(LR)`
- **Agent-based model:** per-actor utility functions weight own-damage, escalation signaling, proxy success, and relationship dimensions; expected-utility maximization with Gaussian noise
- **Damage expectancy:** `DE = 1 − (1 − Pk)^n`, with `Pk ≈ 1 − exp(−ln(2) · (LR/CEP)² · 0.35) · f(hardening)`
- **Nash equilibrium:** pure-strategy solver checks each 3×3 cell for bilateral best-response stability
- **Keplerian orbits:** circular orbit approximation with `θ(t) = M₀ + √(μ/a³) · t`; inclination and RAAN rotations applied in world frame
- **Bayesian network inference:** forward Monte Carlo sampling in topological order; logistic CPTs; Pearl's do-operator via edge severing
- **Principals deliberation:** 5-dimensional utility functions, voice-keyed template composition, round-dependent response logic

Parameters are illustrative and for academic purposes only. Not operational products.

---

## Sources

ACLED · Al Jazeera · AP News · Arab Center DC · Axios · Bloomberg · CFR Global Conflict Tracker · CNBC · CNN · Counter Extremism Project · CRS · CTC Sentinel · CSIS · EIA · FDD Long War Journal · Financial Times · House of Commons Library · IEA · ISW · MARAD · NPR · PBS NewsHour · Reuters · The Atlantic · The National · Times of Israel · UN Security Council · worldmonitor.app

---

## Disclaimers

Retroactive simulation exercise for academic and educational purposes. No classified or restricted information is used or represented. Fictional elements — HVT profiles, operational coordinates, source networks — are explicitly marked throughout.

Code in this repository was produced in collaboration with [Anthropic's Claude](https://claude.ai). All analytical content and scenario framing were reviewed prior to publication. AI was used for code scaffolding, structure, and formatting. No operational or policy recommendation in this portfolio represents the view of any U.S. government entity.
