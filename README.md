# QuantTutor

An interactive, PhD/Masters-level quantitative finance education platform — delivered as a single self-contained HTML file with zero installation required.

## What it is

QuantTutor teaches graduate-level quant finance through live, explorable mathematics. Every model is interactive in-browser: adjust parameters, run Python code, and see results immediately — no backend, no setup.

**Models covered:**
- **Black–Scholes–Merton (BSM)** — options pricing, Greeks, implied volatility
- **Heston model** — stochastic volatility, vol surface generation
- **Almgren–Chriss (AC)** — optimal execution and market impact
- **Black–Litterman (BL)** — portfolio construction with views
- **CVaR** — tail risk estimation and portfolio optimization

**Platform features:**
- Live Python execution via [Pyodide](https://pyodide.org/) — runs entirely in the browser using WebAssembly
- 25-node skill tree — structured learning path from fundamentals to advanced topics
- Interactive parameter controls — see how vol surfaces, price paths, and risk metrics respond in real time
- Full LaTeX-rendered mathematics alongside executable code

## Usage

Clone and open the HTML file. Nothing else needed.

```bash
git clone https://github.com/Vedanggotmare/quanttutor.git
cd quanttutor
open quanttutor.html        # macOS
start quanttutor.html       # Windows
xdg-open quanttutor.html    # Linux
```

On first load, Pyodide (~10 MB) downloads once from CDN. Subsequent loads are instant.

## Who it's for

- Finance students working through stochastic calculus and derivatives pricing
- Quant researchers wanting a live scratchpad for model intuition
- Instructors who want a portable, self-contained teaching tool

## Tech

Single `.html` file — HTML + CSS + JavaScript + Pyodide (Python-in-browser via WebAssembly). No frameworks, no server, no build step.

## Background

Built as a companion for self-study and teaching. The goal was to make graduate-level quant finance as interactive as a Jupyter notebook, but portable enough to share as a single file with anyone, anywhere.
