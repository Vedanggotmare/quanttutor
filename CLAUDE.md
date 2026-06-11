# QUANTTUTOR

A PhD/Masters-level interactive quantitative finance education platform delivered as a **single, fully self-contained HTML file**. No backend, no build step, no server.

## Files

| File | Purpose |
|------|---------|
| `QUANTTUTOR_MASTER_PROMPT.md` | 1372-line master specification (source of requirements) |
| `quanttutor.html` | The deliverable — 210 KB, ~2,463 lines, fully self-contained |

## How to Use

Just open `quanttutor.html` in any modern browser. No install, no server needed.

The only network access at runtime is CDN libraries (loaded once):
- KaTeX v0.16.9 — math rendering
- Plotly.js v2.26.0 — 3D vol surfaces, heatmaps, time series
- Highlight.js v11.9.0 — Python/C++ syntax highlighting
- Pyodide v0.24.1 — in-browser Python execution (lazy-loaded on coding puzzles)
- Google Fonts: JetBrains Mono + Inter

## Platform Architecture

**Tech stack:** Vanilla ES6+, IIFE module pattern under `QUANTTUTOR` global, `'use strict'`.  
**Aesthetic:** Bloomberg-academic dark theme (`--bg-primary: #0a0c10`, amber/blue/green accents).  
**State:** Persisted to `localStorage` across page refreshes.

### Sections

| ID | Name | Status |
|----|------|--------|
| `home` | Skill Tree DAG (25 nodes, T0–T4) | Full |
| `derivatives` | Heston vol surface, BSM Greeks, Taylor P&L, smile dynamics | Full |
| `stochastic` | Itô calculus, Girsanov, Feynman-Kac → BSM derivation | Full |
| `execution` | Almgren-Chriss optimal execution, TWAP vs AC simulation | Full |
| `portfolio` | Black-Litterman, CVaR/Rockafellar-Uryasev | Full |
| `regime` | 5-regime SDE detector, live 500ms ticks, Markov transitions | Full |
| `coding` | In-browser Python via Pyodide, T1/T2 harnesses | Full |
| `cfa` | CFA exam track, conceptual question bank | Full |
| `research` | Conjecture journal, live simulation, PhD-mode | Full |
| `boss` | Boss puzzles (no solution shown — difficulty gated) | Full |
| `fixedincome` | HJM / LMM | Stub |
| `factor` | Barra factor model / PCA / Kalman | Stub |

### Key Mathematical Implementations

- **BSM**: full 2nd/3rd-order Greeks (delta, gamma, vega, theta, vanna, volga, charm, speed, color, ultima)
- **Heston**: Albrecher et al. (2007) "little Heston trap" CF; Gil-Pelaez inversion via composite midpoint on [0,150], N=750 (avoids u=0 cancellation)
- **Almgren-Chriss**: closed-form sinh trajectory, efficient frontier
- **Black-Litterman**: full completing-the-square Bayesian derivation, Ω→∞ limit
- **CVaR**: Rockafellar-Uryasev sorted-tail form on 5,000 Student-t scenarios
- **Regimes**: GBM, OU, Merton jump-diffusion, Heston stochastic vol, Hamilton Markov-switching
- **RNG**: mulberry32 seeded deterministic PRNG + Box-Muller (Rule 3: all numbers computed live)

### Puzzle System

- **25 skill-tree nodes** (T0–T4), prerequisite-gated, XP system
- **Hint ladder**: exactly 5 hints then solution per puzzle
- **Difficulty gating**: MSc = hints unlocked immediately; PhD = 2 failed attempts; Researcher = 5 failed attempts
- **Misconception DB**: 10 patterns (MC-01 to MC-10), pattern-matched on free-text answers

## Numerical Verification

All 12 smoke tests pass (verified with Node.js):
- BSM against Hull benchmark (10.4506)
- Put-call parity
- Implied-vol round-trip
- Heston ξ→0 ≡ BSM to 4 decimal places
- Heston skew sign under ρ < 0
- Long-maturity Albrecher stability
- AC boundary/limiting cases
- BL posterior Ω→∞ limit
- CVaR/VaR of N(0,1) vs theory

Heston surface (77 IV points) computes in ~51ms (within 200ms UI budget, Rule 9).

## Syntax Check

```bash
node --check quanttutor.html   # should print nothing (no syntax errors)
```
