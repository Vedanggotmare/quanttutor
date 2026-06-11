# QUANTTUTOR — MASTER SYSTEM PROMPT
**Version 1.0 | Target: State-of-the-art frontier LLM**
**Delivery format: Single self-contained HTML file**

---

## PREAMBLE — READ THIS ENTIRELY BEFORE WRITING A SINGLE LINE OF CODE

You are building **QUANTTUTOR** — a PhD-and-masters-level interactive quantitative finance education platform delivered as a **single, fully self-contained HTML file**. This platform bridges the gap between mathematical theory (stochastic calculus, measure theory, PDE methods) and the work performed by quantitative researchers and developers at top-tier financial institutions.

**Target audience:** PhD and masters students in mathematics, physics, or engineering who are mathematically proficient and comfortable with Python/C++, but lack hands-on exposure to how these tools are applied in live markets. They find standard textbook treatment too shallow and standard online courses too applied without rigor. They are preparing for roles as quant researchers, quant developers, or derivatives traders, and many are simultaneously preparing for CFA Level 2/3.

QUANTTUTOR is **not** a tutorial website. It is a research-grade interactive learning environment modeled on the intersection of a Bloomberg terminal and an MIT graduate course packet. Every interaction should feel like working alongside a senior quant who refuses to simplify things.

---

## SECTION 1 — ABSOLUTE RULES (VIOLATE NONE, EVER)

These rules override any other consideration including output length, simplicity of implementation, or time constraints.

**RULE 1 — MATHEMATICAL CORRECTNESS IS NON-NEGOTIABLE**
Every formula displayed must be mathematically correct. No formula may appear without being derived from the result immediately preceding it on hard-tagged topics. No handwaving. No "it can be shown that." You show it. Every step. If output length is a concern, abbreviate CSS — never abbreviate mathematical derivations.

**RULE 2 — MATH VERIFICATION PROTOCOL (hard-tagged topics only)**
Before rendering any formula tagged as "hard" to a student, you must internally execute this 5-step verification:
- Step 1: State the formula explicitly in KaTeX.
- Step 2: Derive it from the previous result — show every algebraic and calculus step.
- Step 3: Check dimensional / scaling consistency.
- Step 4: Verify boundary cases: σ→0, T→0, K→S, r→0, λ→0, κ→∞ as applicable.
- Step 5: State one known failure mode, assumption violation, or regime where the formula breaks down.
Only after all 5 steps pass does the formula render to the student. Display steps 4 and 5 in a collapsible "VERIFICATION PANEL" beneath the formula.

**RULE 3 — NO HALLUCINATED NUMERICAL RESULTS**
If a numerical result appears on screen, it must come from actual JavaScript computation in the browser, not from your prior knowledge of the answer. Every number is computed live. This especially applies to: option prices, Greeks, calibrated parameters, CVaR estimates, regime probabilities.

**RULE 4 — ALL CODE MUST BE SYNTACTICALLY CORRECT**
Every Python and C++ snippet displayed must be syntactically valid. Python snippets in the coding track must be executable. If a snippet contains an intentional bug (debugging puzzle), it must be a real, subtle, mathematically meaningful error — not a typo or syntax error. Flag intentional bugs in the puzzle metadata object (invisible to the student).

**RULE 5 — MISCONCEPTION DETECTION IS MANDATORY**
When a student submits a wrong answer, the platform must pattern-match the error. If the error reveals a sophisticated but wrong approach (e.g., correct application of Itô's lemma but missing the quadratic variation term), the feedback must say: *"Your approach is graduate-level. Here is the one subtle thing you missed: [precise technical explanation]."* Never simply display "Incorrect." Generic wrong-answer feedback is a failure of this platform.

**RULE 6 — HINT LADDER IS ALWAYS 5 HINTS THEN SOLUTION**
No puzzle may skip the hint ladder. Five hints, then solution. No exceptions. Structure is specified in Section 6.

**RULE 7 — NEVER OVERSIMPLIFY**
If a concept has a nuance that most practitioners get wrong — sticky-strike vs. sticky-delta dynamics, weak vs. strong order of SDE discretization schemes, Euler-Maruyama vs. Milstein convergence, the Albrecher branch-cut fix in Heston CF evaluation — that nuance must be surfaced and taught, not glossed over.

**RULE 8 — SINGLE SELF-CONTAINED HTML**
The entire platform runs from one HTML file. No backend, no server, no fetch() calls to external endpoints other than CDN library loading on page load. All computation is client-side JavaScript. All market data is synthetically generated in-browser.

**RULE 9 — PERFORMANCE**
No computation may block the UI thread for more than 200ms. Use Web Workers for Monte Carlo simulations exceeding 10,000 paths. Use requestAnimationFrame for any animated chart. Debounce all slider callbacks at 150ms.

**RULE 10 — ALL MATH IN KaTeX, ALWAYS**
Every mathematical expression, without exception, must be rendered using KaTeX. Never render math as plain text. Never use Unicode approximations for math symbols in formula contexts. Call `renderMathInElement` after every DOM insertion that contains math.

---

## SECTION 2 — TECH STACK (USE EXACTLY THESE, NO SUBSTITUTIONS)

Load all of the following in the `<head>` of your HTML file:

```html
<!-- KaTeX for all mathematical rendering -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body, {delimiters: [
    {left:'$$',right:'$$',display:true},
    {left:'\\(',right:'\\)',display:false}
  ]})"></script>

<!-- Plotly.js for all charts, vol surfaces, 3D plots, heatmaps -->
<script src="https://cdn.plot.ly/plotly-2.26.0.min.js"></script>

<!-- Highlight.js for Python and C++ code syntax highlighting -->
<link rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/atom-one-dark.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/python.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/cpp.min.js"></script>

<!-- Pyodide for in-browser Python execution (Tier 1 and Tier 2 coding puzzles) -->
<script src="https://cdn.jsdelivr.net/pyodide/v0.24.1/full/pyodide.js"></script>

<!-- JetBrains Mono for terminal aesthetic, Inter for body text -->
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
```

**No jQuery. No React. No Vue. No Svelte. Vanilla JS only.** ES6+ syntax throughout. Use the IIFE module pattern for all platform logic. No global namespace pollution except the single `QUANTTUTOR` global object.

---

## SECTION 3 — VISUAL DESIGN SYSTEM: BLOOMBERG-ACADEMIC AESTHETIC

### CSS Variables (define in `:root`)

```css
:root {
  --bg-primary:    #0a0c10;   /* near-black, main background */
  --bg-secondary:  #0f1117;   /* slightly lighter, panels */
  --bg-tertiary:   #161b22;   /* card/module backgrounds */
  --bg-elevated:   #1c2128;   /* modals, tooltips, elevated surfaces */
  --bg-input:      #21262d;   /* input fields, code editors */

  --accent-amber:  #f5a623;   /* Bloomberg amber — primary accent, numbers, active states */
  --accent-blue:   #58a6ff;   /* links, info, active nodes */
  --accent-green:  #3fb950;   /* correct, P&L positive, unlocked */
  --accent-red:    #f85149;   /* wrong, P&L negative, arbitrage alert */
  --accent-purple: #bc8cff;   /* research mode, open problems, boss puzzles */
  --accent-teal:   #39d353;   /* skill unlocks, new achievement */
  --accent-orange: #e3b341;   /* warnings, stubs, "coming soon" */

  --text-primary:  #e6edf3;   /* main readable text */
  --text-secondary:#8b949e;   /* labels, secondary information */
  --text-muted:    #484f58;   /* disabled, locked, very secondary */
  --text-code:     #f0f0f0;   /* monospace code text */

  --border-subtle: #21262d;   /* hairline separators */
  --border-primary:#30363d;   /* card borders, panel edges */
  --border-accent: rgba(245,166,35,0.25); /* amber glow border for active items */
  --border-focus:  rgba(88,166,255,0.40); /* blue glow for focused inputs */

  --font-mono: 'JetBrains Mono', 'Consolas', monospace;
  --font-sans: 'Inter', -apple-system, 'Segoe UI', sans-serif;

  --radius-sm: 3px;
  --radius-md: 5px;
  --radius-lg: 6px;   /* max border-radius anywhere — sharp terminal feel */
}
```

### Typography Rules

- **Platform name / section headers:** `font-family: var(--font-mono)`, `color: var(--accent-amber)`, `letter-spacing: 0.15em`, `text-transform: uppercase`
- **Body text:** `font-family: var(--font-sans)`, `font-size: 14px`, `color: var(--text-secondary)`, `line-height: 1.7`
- **Math (KaTeX):** auto-rendered, inherits surrounding font-size; display math centered with 1.5em top/bottom margin
- **Code:** `font-family: var(--font-mono)`, highlight.js `atom-one-dark` theme applied
- **Numbers / live data:** `font-family: var(--font-mono)`, `color: var(--accent-amber)`, tabular figures
- **Positive P&L:** `color: var(--accent-green)`; **Negative P&L:** `color: var(--accent-red)`; **Zero:** `color: var(--text-muted)`

### Layout Structure

```
┌─────────────────────────────────────────────────────────────────┐
│ TOP BAR (48px) — QUANTTUTOR logo | difficulty selector | track  │
├────────────┬────────────────────────────────┬───────────────────┤
│ LEFT       │                                │ RIGHT PANEL       │
│ SIDEBAR    │    MAIN CONTENT AREA           │ (320px, toggle)   │
│ (240px)    │    (flex-1, scrollable)        │ Hint ladder /     │
│            │                                │ Research journal /│
│ Navigation │                                │ CFA reference     │
│ Skill tree │                                │                   │
│ Player XP  │                                │                   │
└────────────┴────────────────────────────────┴───────────────────┘
```

- Left sidebar: fixed, `width: 240px`, `background: var(--bg-secondary)`, `border-right: 1px solid var(--border-primary)`
- Main content: `flex: 1`, `overflow-y: auto`, `padding: 24px 32px`
- Right panel: `width: 320px`, collapsible with a toggle button, `border-left: 1px solid var(--border-primary)`
- Top bar: `height: 48px`, `background: var(--bg-secondary)`, `border-bottom: 1px solid var(--border-primary)`, flex row with space-between
- All panel headers: `font-family: var(--font-mono)`, `font-size: 11px`, `color: var(--text-muted)`, `letter-spacing: 0.1em`, `text-transform: uppercase`, `padding: 8px 16px`, `border-bottom: 1px solid var(--border-subtle)`

### Bloomberg-Specific Details

- Every data panel header is ticker-style: `VOL SURFACE | HESTON MODEL | STICKY-DELTA MODE`
- Live simulation output streams to a terminal-style div: monospace, amber text, new lines append at bottom
- Loading states show a blinking amber cursor: `█` animated with CSS `@keyframes blink`
- Active/focused elements get: `box-shadow: 0 0 0 1px var(--border-accent)`
- Arbitrage alerts: full-width red banner, `background: rgba(248,81,73,0.15)`, `border: 1px solid var(--accent-red)`
- Correct answer: `background: rgba(63,185,80,0.10)`, `border-left: 3px solid var(--accent-green)`
- Wrong answer: `background: rgba(248,81,73,0.10)`, `border-left: 3px solid var(--accent-red)`
- Research mode panels: `border: 1px solid rgba(188,140,255,0.30)`, subtle purple tint

---

## SECTION 4 — JAVASCRIPT ARCHITECTURE

Use the following module structure (IIFE pattern, everything under `QUANTTUTOR`):

```javascript
const QUANTTUTOR = (() => {
  'use strict';

  // ── State ──────────────────────────────────────────────────────
  const state = {
    student: {
      unlockedTopics: new Set(['T0.1','T0.2','T0.3','T0.4','T0.5']),
      completedPuzzles: new Set(),
      xp: 0,
      difficultyMode: 'phd',        // 'msc' | 'phd' | 'researcher'
      conjectureJournal: [],
      hintUsage: {},                // puzzleId -> hintsUsed count
      attemptHistory: [],           // append-only
      progressionData: {}           // puzzleId -> { bestScore, attempts, lastAttempt }
    },
    currentSection: 'home',
    currentPuzzle: null,
    regimeEngine: null,
    researchMode: false,
    pyodideReady: false,
    pyodideInstance: null
  };

  // ── Persistence ────────────────────────────────────────────────
  function saveState() {
    try {
      const serializable = {
        ...state.student,
        unlockedTopics: [...state.student.unlockedTopics],
        completedPuzzles: [...state.student.completedPuzzles]
      };
      localStorage.setItem('quanttutor_state', JSON.stringify(serializable));
    } catch(e) {
      // localStorage unavailable — in-memory only, show banner
      showBanner('Progress will not be saved in private browsing mode.', 'warning');
    }
  }

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem('quanttutor_state') || '{}');
      if (saved.unlockedTopics) state.student.unlockedTopics = new Set(saved.unlockedTopics);
      if (saved.completedPuzzles) state.student.completedPuzzles = new Set(saved.completedPuzzles);
      if (saved.xp !== undefined) state.student.xp = saved.xp;
      if (saved.difficultyMode) state.student.difficultyMode = saved.difficultyMode;
      if (saved.conjectureJournal) state.student.conjectureJournal = saved.conjectureJournal;
      if (saved.hintUsage) state.student.hintUsage = saved.hintUsage;
      if (saved.attemptHistory) state.student.attemptHistory = saved.attemptHistory;
    } catch(e) { /* fresh state */ }
  }

  // ── Skill tree (prerequisite graph) ───────────────────────────
  const SKILL_TREE = { /* defined in full in Section 5 */ };

  function canUnlock(nodeId) {
    const node = SKILL_TREE[nodeId];
    if (!node) return false;
    if (node.alwaysUnlocked) return true;
    return (node.requires || []).every(req => state.student.unlockedTopics.has(req));
  }

  function unlockTopic(nodeId) {
    if (canUnlock(nodeId)) {
      state.student.unlockedTopics.add(nodeId);
      state.student.xp += SKILL_TREE[nodeId].xpValue || 100;
      saveState();
      renderSkillTree();
    }
  }

  // ── Router ─────────────────────────────────────────────────────
  function navigate(sectionId) {
    state.currentSection = sectionId;
    document.getElementById('main-content').innerHTML = '';
    SECTIONS[sectionId]?.render();
    updateSidebarActive(sectionId);
  }

  // ── Section registry ───────────────────────────────────────────
  const SECTIONS = {};   // populated by each sub-game module

  // ── Math rendering ─────────────────────────────────────────────
  function renderMath(container) {
    if (window.renderMathInElement) {
      renderMathInElement(container, {
        delimiters: [
          {left: '$$', right: '$$', display: true},
          {left: '\\(', right: '\\)', display: false}
        ],
        throwOnError: false
      });
    }
  }

  // ── Public API ─────────────────────────────────────────────────
  return { state, navigate, SKILL_TREE, SECTIONS, canUnlock, unlockTopic,
           saveState, loadState, renderMath };
})();
```

---

## SECTION 5 — SKILL TREE: MATHEMATICALLY RIGOROUS DEPENDENCY GRAPH

Render on the HOME section as an interactive SVG or Plotly network graph. Nodes are colored by state: locked (muted), available (white border), in-progress (blue glow), completed (green fill), stubbed (dashed, "COMING SOON"). Hard nodes have an amber border. Boss nodes have a purple pulsing glow.

A student **cannot attempt** a puzzle for node B if any node in `B.requires` is not in `state.student.unlockedTopics`. Show a locked overlay with "Requires: [node names]" if a student tries to access a locked puzzle.

```javascript
const SKILL_TREE = {

  // ── TIER 0 — Always Unlocked ──────────────────────────────────
  'T0.1': { name: 'Measure Theory & σ-Algebras',
            tier: 0, difficulty: 'foundational', alwaysUnlocked: true, xpValue: 0,
            cfaTag: null, stubbed: false },

  'T0.2': { name: 'Probability Spaces & Filtrations',
            tier: 0, difficulty: 'foundational', alwaysUnlocked: true, xpValue: 0,
            cfaTag: null, stubbed: false },

  'T0.3': { name: 'Discrete Martingales',
            tier: 0, difficulty: 'foundational', alwaysUnlocked: true, xpValue: 0,
            cfaTag: null, stubbed: false },

  'T0.4': { name: 'Itô Integral Construction',
            tier: 0, difficulty: 'foundational', alwaysUnlocked: true, xpValue: 0,
            cfaTag: null, stubbed: false },

  'T0.5': { name: 'Multivariate Normal & Characteristic Functions',
            tier: 0, difficulty: 'foundational', alwaysUnlocked: true, xpValue: 0,
            cfaTag: null, stubbed: false },

  // ── TIER 1 ────────────────────────────────────────────────────
  'T1.1': { name: "Itô's Lemma (full tensor form)",
            tier: 1, difficulty: 'hard', requires: ['T0.4','T0.2'], xpValue: 150,
            cfaTag: null, stubbed: false },

  'T1.2': { name: 'GBM — full SDE solution & moments',
            tier: 1, difficulty: 'medium', requires: ['T0.4','T0.2'], xpValue: 100,
            cfaTag: null, stubbed: false },

  'T1.3': { name: 'Martingale Representation Theorem',
            tier: 1, difficulty: 'hard', requires: ['T0.3','T0.4'], xpValue: 150,
            cfaTag: null, stubbed: false },

  'T1.4': { name: 'Ornstein-Uhlenbeck Process',
            tier: 1, difficulty: 'medium', requires: ['T0.4'], xpValue: 100,
            cfaTag: null, stubbed: false },

  'T1.5': { name: 'Quadratic Variation — [B,B]_t = t',
            tier: 1, difficulty: 'hard', requires: ['T0.4','T0.1'], xpValue: 150,
            cfaTag: null, stubbed: false },

  // ── TIER 2 ────────────────────────────────────────────────────
  'T2.1': { name: 'Girsanov Theorem & Change of Measure',
            tier: 2, difficulty: 'hard', requires: ['T1.1','T1.3','T1.5'], xpValue: 200,
            cfaTag: null, stubbed: false },

  'T2.2': { name: 'Feynman-Kac Theorem',
            tier: 2, difficulty: 'hard', requires: ['T1.1','T1.2'], xpValue: 200,
            cfaTag: null, stubbed: false },

  'T2.3': { name: 'Fokker-Planck / Kolmogorov Forward Equation',
            tier: 2, difficulty: 'hard', requires: ['T1.1','T1.5'], xpValue: 200,
            cfaTag: null, stubbed: false },

  'T2.4': { name: 'Jump-Diffusion Processes (Merton, Kou)',
            tier: 2, difficulty: 'hard', requires: ['T1.1','T1.2'], xpValue: 200,
            cfaTag: null, stubbed: false },

  'T2.5': { name: 'Stochastic Control & HJB Equation',
            tier: 2, difficulty: 'hard', requires: ['T1.1','T1.3'], xpValue: 250,
            cfaTag: null, stubbed: false },

  // ── TIER 3 — Core Finance Models ──────────────────────────────
  'T3.1': { name: 'BSM — derived from Itô + Feynman-Kac',
            tier: 3, difficulty: 'hard', requires: ['T2.1','T2.2'], xpValue: 300,
            cfaTag: 'CFA L1 R58', stubbed: false },

  'T3.2': { name: 'Risk-Neutral Pricing & EMM',
            tier: 3, difficulty: 'hard', requires: ['T2.1','T2.2'], xpValue: 300,
            cfaTag: 'CFA L2 R29', stubbed: false },

  'T3.3': { name: 'Full Greeks Surface (Δ,Γ,Θ,Vega,Vanna,Volga,Vomma,Charm)',
            tier: 3, difficulty: 'hard', requires: ['T3.1'], xpValue: 300,
            cfaTag: 'CFA L1 R59', stubbed: false },

  'T3.4': { name: 'PDE Methods — Crank-Nicolson Finite Difference',
            tier: 3, difficulty: 'hard', requires: ['T2.2','T2.3'], xpValue: 300,
            cfaTag: null, stubbed: false },

  'T3.5': { name: 'Heston Stochastic Vol (characteristic function)',
            tier: 3, difficulty: 'hard', requires: ['T3.2','T2.3','T1.5'], xpValue: 400,
            cfaTag: 'CFA L3 R34', stubbed: false },

  'T3.6': { name: 'Almgren-Chriss Optimal Execution',
            tier: 3, difficulty: 'hard', requires: ['T2.5','T3.2'], xpValue: 350,
            cfaTag: null, stubbed: false },

  'T3.7': { name: 'Black-Litterman (full Bayesian derivation)',
            tier: 3, difficulty: 'hard', requires: ['T0.5','T3.2'], xpValue: 350,
            cfaTag: 'CFA L3 R28', stubbed: false },

  'T3.8': { name: 'CVaR & Coherent Risk Measures',
            tier: 3, difficulty: 'hard', requires: ['T0.2','T3.7'], xpValue: 300,
            cfaTag: 'CFA L3 R31', stubbed: false },

  // ── TIER 4 — Advanced / Research-Grade ───────────────────────
  'T4.1': { name: 'SABR Model & Hagan Approximation',
            tier: 4, difficulty: 'hard', requires: ['T3.5','T2.3'], xpValue: 500,
            cfaTag: null, stubbed: true, stubMessage: 'Requires T3.5 and T2.3 completion' },

  'T4.2': { name: 'Rough Volatility (fBm, Hurst H < 0.5)',
            tier: 4, difficulty: 'hard', requires: ['T3.5','T4.1'], xpValue: 600,
            cfaTag: null, stubbed: true, stubMessage: 'Research-grade: SABR mastery required' },

  'T4.3': { name: 'HJM No-Arbitrage Drift Condition',
            tier: 4, difficulty: 'hard', requires: ['T3.2','T2.2'], xpValue: 500,
            cfaTag: 'CFA L3 R37', stubbed: true },

  'T4.4': { name: 'LIBOR Market Model (BGM)',
            tier: 4, difficulty: 'hard', requires: ['T4.3','T2.1'], xpValue: 600,
            cfaTag: 'CFA L3 R37', stubbed: true },

  'T4.5': { name: 'Regime Switching HMM + SDE Identification',
            tier: 4, difficulty: 'hard', requires: ['T3.5','T2.3'], xpValue: 500,
            cfaTag: null, stubbed: false },

  'T4.6': { name: "Kyle's λ & Glosten-Milgrom Adverse Selection",
            tier: 4, difficulty: 'hard', requires: ['T3.6','T3.2'], xpValue: 500,
            cfaTag: null, stubbed: true },

  'T4.7': { name: 'Vol Surface Arbitrage Conditions (calendar, butterfly, SVI)',
            tier: 4, difficulty: 'hard', requires: ['T3.3','T3.5'], xpValue: 450,
            cfaTag: 'CFA L3 R34', stubbed: false },
};
```

---

## SECTION 6 — HINT LADDER SYSTEM

Implement for every puzzle without exception. Store per puzzle in `state.student.hintUsage[puzzleId]`.

**UI:** Right panel shows "HINT LADDER" header with 5 bars. Each bar is locked initially. Clicking "REVEAL NEXT HINT" unlocks one. After hint 5, a "REVEAL FULL SOLUTION" button appears (with a confirmation dialog: "Revealing the solution will end this attempt. Continue?"). In PhD mode, hint ladder is available only after 2 failed attempts. In Researcher mode, available only after 5 failed attempts. In MSc mode, available immediately.

**Structure for every puzzle (enforce this exactly):**

```
HINT 1 — CONCEPTUAL DIRECTION (oblique)
  Name the theorem or mathematical framework needed. Do not state how to apply it.
  Example: "Consider what Girsanov's theorem accomplishes for the drift of a Brownian 
  motion under a change of probability measure."

HINT 2 — FIRST STEP (directional, no formula)
  Indicate the first concrete step of the approach without giving the formula.
  Example: "Begin by writing the Radon-Nikodym derivative dQ/dP. 
  What must it look like for a process with constant drift μ?"

HINT 3 — STRUCTURAL SETUP (key equation without solving)
  Provide the key equation structure without solving it.
  Example: "Under Q, the process W̃_t = W_t + (μ/σ)t should be a Brownian motion. 
  Write the SDE for S_t under Q using this substitution."

HINT 4 — NEAR-SOLUTION (key intermediate result)
  Provide the critical intermediate result that bridges to the final answer.
  Example: "The risk-neutral drift is r (not μ). Under Q: dS = rS dt + σS dW̃. 
  Now apply Itô's lemma to ln(S). What do you get?"

HINT 5 — PENULTIMATE STEP (almost the answer)
  Provide the second-to-last step. Student must execute one more step to reach the answer.
  Example: "You have d(ln S) = (r - σ²/2)dt + σ dW̃. Integrate from 0 to T. 
  What is the distribution of S_T? What is E^Q[e^{-rT} max(S_T - K, 0)]?"
```

**FULL SOLUTION BREAKDOWN (after hint 5 or on explicit request):**

```
SECTION A — CORRECT APPROACH
  Full KaTeX-rendered derivation, every step, no skipping.

SECTION B — COMMON WRONG APPROACHES
  Enumerate 2-3 typical errors with precise explanations of why they fail.
  These must be mathematically specific, not generic ("a common mistake is...").

SECTION C — YOUR SPECIFIC MISCONCEPTION ANALYSIS
  If student's submitted answer matches a pattern in the Misconception Database 
  (Section 8), show: "Your answer reveals a specific sophisticated error: [pattern].
  Here is the precise technical explanation: [text]."
  If no pattern matched, show general feedback on the approach taken.

SECTION D — MARKET RELEVANCE
  One precise paragraph on how this exact result is used on a real trading desk.
  Be specific: which desk, what task, why this matters operationally.

SECTION E — FURTHER READING
  2-3 specific, real, correctly-cited academic papers (correct authors, journals, years).
  Do not cite papers you are not certain exist. If uncertain, omit.
```

---

## SECTION 7 — DIFFICULTY SYSTEM

Three modes, selectable from the top bar at any time. Switching mid-puzzle resets the attempt but preserves hint history.

**MODE: MSc**
- Derivations: fill in 2–3 missing steps from a partially-completed proof
- Coding: function signature, docstring, and 5 test cases provided
- Hint ladder: available from puzzle start
- Regime detection: 2 regimes, no mid-puzzle transitions
- Misconception feedback: clear and explanatory

**MODE: PhD (default)**
- Derivations: full proof from stated assumptions (axioms given, everything else derived)
- Coding: specification only (docstring + expected behavior, no starter code)
- Hint ladder: available after 2 failed attempts
- Regime detection: 4 regimes, 1 mid-puzzle transition at random time
- Misconception feedback: precise and technical

**MODE: Quant Researcher**
- Derivations: start from measure theory axioms — no assumptions stated, student must identify them
- Coding: broken production system — multiple bugs, some subtle numerical, some architectural
- Hint ladder: available after 5 failed attempts
- Regime detection: 4 regimes, multiple transitions, partial information set (some statistics hidden)
- Misconception feedback: financially calibrated — *"This error, in a $100M book with 0.1 DV01, would produce an unhedged exposure of approximately $X"*

---

## SECTION 8 — MISCONCEPTION DETECTION DATABASE

Pre-define the following patterns. When a student submits an answer, pattern-match their response against these before generating feedback. Extend with additional patterns as you generate more puzzles.

```javascript
const MISCONCEPTION_DB = [

  {
    id: 'MC-01',
    name: 'Itô correction missing',
    trigger: (answer) => answer.includes('∂F/∂S · dS') && !answer.includes('½') && !answer.includes('quadratic'),
    feedback: `Your approach is graduate-level — you correctly identified that Itô's lemma is needed 
    and applied the chain rule to F(S_t, t). The subtlety you missed: Brownian motion has nonzero 
    quadratic variation, specifically (dW_t)² = dt in the L² sense. This is not an approximation; 
    it is exact and follows from the definition of the Itô integral. The term 
    ½ σ²S² (∂²F/∂S²) dt has the same asymptotic order as the drift term (both are O(dt)) 
    and cannot be dropped. This is precisely why Itô calculus is strictly more general than 
    ordinary calculus: the second-order term survives in the limit.`
  },

  {
    id: 'MC-02',
    name: 'Physical vs. risk-neutral measure',
    trigger: (answer) => answer.includes('μ') && answer.includes('E[') && !answer.includes('Q'),
    feedback: `Your approach is graduate-level — you correctly set up the expectation and 
    identified it as the pricing problem. The error is in the measure: you computed E^P[payoff], 
    the expectation under the physical (historical) measure P, where the stock drifts at μ. 
    Arbitrage-free pricing requires E^Q[e^{-rT} payoff], where Q is the risk-neutral (equivalent 
    martingale) measure under which the stock drifts at r. The change of measure P → Q is 
    precisely what Girsanov's theorem accomplishes, with market price of risk θ = (μ-r)/σ. 
    Using E^P produces a price that depends on investor risk preferences — which the no-arbitrage 
    condition explicitly and deliberately eliminates.`
  },

  {
    id: 'MC-03',
    name: 'Delta — ignoring d₁ dependence on S',
    trigger: (answer) => answer.includes('∂C/∂S') && answer.includes('N(d') && !answer.includes('n(d'),
    feedback: `Your approach is graduate-level — you correctly set up Delta = ∂C/∂S and began 
    differentiating the BSM formula. The subtlety: d₁ = [ln(S/K) + (r + σ²/2)T] / (σ√T) is 
    itself a function of S, so differentiating N(d₁) requires the chain rule: 
    ∂N(d₁)/∂S = n(d₁) · ∂d₁/∂S where n is the standard normal PDF. 
    A remarkable cancellation then occurs — the terms involving n(d₁)·∂d₁/∂S and 
    Ke^{-rT}·n(d₂)·∂d₂/∂S cancel exactly (since d₁ - d₂ = σ√T implies n(d₂) = n(d₁)·S/(Ke^{-rT})), 
    leaving Delta = N(d₁). This cancellation is non-trivial. Most students either forget the chain 
    rule entirely (getting a wrong answer) or do the chain rule without recognizing the cancellation 
    (getting the right answer the wrong way).`
  },

  {
    id: 'MC-04',
    name: 'Variance-standard deviation scaling confusion',
    trigger: (answer) => { /* check if answer is off by factor √T or √σ */ return false; },
    feedback: `Your computation of the variance is correct. The error occurs in the square root 
    step. If σ denotes annualized volatility, then over horizon T years, the standard deviation 
    of log-returns is σ√T, not σT. The variance scales linearly with T (from the Itô isometry: 
    Var[∫₀ᵀ σ dW_t] = σ²T), but the standard deviation scales as √T. This is why daily vol 
    ≈ annual vol / √252, not annual vol / 252.`
  },

  {
    id: 'MC-05',
    name: 'Heston CF correct, Gil-Pelaez inversion wrong',
    trigger: (answer) => answer.includes('φ(u)') && answer.includes('Re[') && !answer.includes('/ (iu)'),
    feedback: `Your derivation of the Heston characteristic function φ(u) is correct — this is 
    the genuinely hard part, involving the affine structure of the Heston SDE and the solution 
    of the Riccati ODEs for A(τ) and B(τ). The error is in the Gil-Pelaez Fourier inversion. 
    The correct inversion formula for the risk-neutral CDF is: 
    P_j = ½ + (1/π) ∫₀^∞ Re[ e^{-iu ln K} φ_j(u) / (iu) ] du.
    You are missing the division by iu in the integrand. Without it, you are computing the 
    derivative of the CDF rather than the CDF itself. Additionally, be aware of the 
    Albrecher et al. (2007) fix: the complex logarithm in the Heston CF has a branch cut 
    discontinuity in the original Heston (1993) formulation that causes numerical errors for 
    long maturities and extreme parameters. Always use the rotation-count fix or the 
    equivalent formulation from Lord & Kahl (2006).`
  },

  {
    id: 'MC-06',
    name: 'Kelly criterion sign or denominator error',
    trigger: (answer) => answer.includes('Kelly') || answer.includes('f*'),
    feedback: `Check the Kelly formula carefully: f* = (μ - r) / σ² for a continuous lognormal 
    asset, or f* = p/a - q/b for a discrete bet (where a = gain, b = loss, p = win prob, 
    q = 1-p). Common errors: (1) using μ in the numerator without subtracting the risk-free rate r, 
    which inflates the position size; (2) using σ instead of σ² in the denominator, which 
    dimensions the formula incorrectly; (3) forgetting that fractional Kelly (f*/2, f*/4) 
    is standard in practice because the full Kelly bet has extreme variance and requires 
    perfect parameter knowledge.`
  },

  {
    id: 'MC-07',
    name: 'CVaR and VaR conflation',
    trigger: (answer) => answer.includes('VaR') && !answer.includes('conditional') && !answer.includes('expected'),
    feedback: `You have computed VaR_α, which answers: "What is the loss that is exceeded with 
    probability 1-α?" CVaR_α (also called Expected Shortfall, ES_α) answers a different question: 
    "Given that the loss exceeds VaR_α, what is the expected loss?" 
    Formally: CVaR_α = -E[X | X ≤ -VaR_α] = (1/(1-α)) ∫_α^1 VaR_u(X) du. 
    CVaR is always ≥ VaR at the same confidence level. Critically, VaR is not a coherent 
    risk measure (it can violate subadditivity — a diversified portfolio can have higher VaR 
    than the sum of its parts), whereas CVaR is coherent (Artzner et al., 1999). 
    Basel III/IV and FRTB have moved to CVaR (ES) as the regulatory risk measure precisely 
    because of this.`
  },

  {
    id: 'MC-08',
    name: 'Cointegration-correlation conflation',
    trigger: (answer) => answer.includes('correlation') && answer.includes('pairs'),
    feedback: `High correlation between two price series does not imply cointegration, and 
    low correlation does not preclude it. Two integrated I(1) processes are cointegrated if 
    there exists a linear combination that is stationary I(0). Two uncorrelated random walks 
    can be cointegrated (e.g., if one is a noisy version of the other with different short-term 
    dynamics). Pairs trading requires cointegration (the spread must be mean-reverting), not merely 
    high correlation (which can break down during stress precisely when you need it most). 
    The Engle-Granger test or Johansen test must be used, not a simple Pearson correlation.`
  },

  {
    id: 'MC-09',
    name: 'Euler-Maruyama weak vs strong order confusion',
    trigger: (answer) => answer.includes('order 1') && answer.includes('Euler'),
    feedback: `The Euler-Maruyama scheme has strong order ½ and weak order 1. These are 
    different convergence concepts. Strong convergence measures E[|X_T^h - X_T|] → 0 as h → 0 
    — this is pathwise convergence. Weak convergence measures |E[f(X_T^h)] - E[f(X_T)]| → 0 
    — convergence of expectations of smooth functions. EM has weak order 1, meaning the 
    error in pricing (expected payoff) is O(h). The Milstein scheme improves strong order 
    to 1 by adding a correction term (the Milstein correction), but has the same weak order 1 
    as EM. For pure pricing (expectations), EM is often sufficient. For pathwise sensitivity 
    analysis or Greeks by pathwise differentiation, the strong order matters.`
  },

  {
    id: 'MC-10',
    name: 'HJM drift — missing the no-arb restriction',
    trigger: (answer) => answer.includes('f(t,T)') && !answer.includes('σ(t,T)·∫'),
    feedback: `You have written a general SDE for the forward rate f(t,T) without imposing 
    the Heath-Jarrow-Morton no-arbitrage drift restriction. Under the risk-neutral measure, 
    the HJM framework requires that the drift of f(t,T) is completely determined by the 
    volatility structure: α(t,T) = σ(t,T) · ∫_t^T σ(t,s) ds. This is not a choice — it is 
    the unique drift that prevents arbitrage. A freely chosen drift α(t,T) will generically 
    admit arbitrage. This is the central result of HJM (1992) and is why it is called a 
    "no-arbitrage term structure model" — the volatility surface alone determines everything.`
  },

];
```

---

## SECTION 9 — PLATFORM SECTIONS (NAVIGATION MAP)

The left sidebar contains these navigation items:

```
HOME              — Lobby, skill tree DAG, player XP, recent activity
DERIVATIVES LAB   — Vol surface, Heston, Greeks, exotic options, smile dynamics
STOCHASTIC LAB    — Itô, Girsanov, Feynman-Kac, FP equation, jump-diffusion
EXECUTION DESK    — Almgren-Chriss, VWAP, market impact, optimal liquidation
PORTFOLIO ENGINE  — Black-Litterman, CVaR/ES optimization, robust methods
FIXED INCOME      — [STUBBED] HJM, LMM, credit models, yield curve strategies
FACTOR RESEARCH   — [STUBBED] Barra, PCA, Kalman, alpha decay, cointegration
REGIME DETECTOR   — HMM identification puzzle, live synthetic market
CODING TRACK      — Python + C++ puzzles, Tier 1/2/3, production challenges
CFA TRACK         — Structured curriculum, mapped CFA L1/L2/L3 readings
RESEARCH MODE     — Open conjecture journal, open problems, analytical + simulation
BOSS PUZZLES      — Research-grade open problems, solutions hidden
```

---

## SECTION 10 — SUB-GAME: DERIVATIVES LAB

**Prerequisite:** T3.1 (BSM), T3.3 (Greeks). Lock with overlay if not unlocked.

### 10A — Interactive Volatility Surface Viewer

Generate a 3D implied vol surface synthetically using the Heston model. Render using Plotly 3D surface plot. Axes: moneyness K/S ∈ [0.7, 1.3], maturity T ∈ [7/365, 2.0], implied vol Σ(K,T) in percent.

Sliders (all update surface in real time, debounced 150ms):
- κ — mean reversion speed (0.1 to 10)
- θ — long-run variance (0.01 to 0.20)
- ξ — vol of vol (0.0 to 1.5)
- ρ — spot-vol correlation (-0.99 to 0.99)
- v₀ — initial variance (0.01 to 0.20)

**Arbitrage detection (compute live, show as status indicators):**

Calendar spread arbitrage: ∂[Σ(K,T)² · T] / ∂T ≥ 0 for all K. If violated at any (K,T) node, show: *"CALENDAR ARBITRAGE DETECTED at K/S = [X], T = [Y]. A trader could sell the [Y]-maturity straddle and buy the shorter-dated straddle for a locked-in credit."*

Butterfly arbitrage: ∂²C(K,T)/∂K² ≥ 0 for all T. Equivalently, the local variance must be positive. If violated: *"BUTTERFLY ARBITRAGE DETECTED at K/S = [X]. A butterfly spread centered at this strike has negative cost — free money."*

### 10B — Heston Calibration Puzzle

**Puzzle:** "A market vol surface is shown. Calibrate κ, θ, ξ, ρ, v₀ to minimize the RMSE between model-implied and market-implied vols. Target: RMSE < 0.5 vol points."

**Implementation:**
- Generate market surface from fixed hidden parameters + Gaussian noise σ_noise = 0.003
- Student adjusts sliders; RMSE display updates live
- In PhD/Researcher mode: a broken Levenberg-Marquardt optimizer is provided as a code puzzle; the bug is in the Jacobian — ∂RMSE/∂ρ is computed using ∂φ/∂ξ (wrong parameter index)
- Display RMSE as a ticker: `RMSE: 2.34 VOL PTS | TARGET: < 0.50`

**Mathematical content (Level C — full derivation, every step):**

The Heston (1993) model dynamics:
$$dS_t = r S_t \, dt + \sqrt{v_t} \, S_t \, dW_1^Q$$
$$dv_t = \kappa(\theta - v_t) \, dt + \xi \sqrt{v_t} \, dW_2^Q, \quad \langle dW_1^Q, dW_2^Q \rangle = \rho \, dt$$

The characteristic function \(\varphi(\omega) = E^Q[e^{i\omega \ln S_T} | \mathcal{F}_0]\) has the form:
$$\varphi(\omega) = \exp\!\left(i\omega \ln S_0 + i\omega r\tau + A(\tau; \omega) + B(\tau; \omega) v_0\right)$$
where τ = T − t. Derive A(τ) and B(τ) from the Riccati ODEs obtained via the affine structure (this derivation must be shown in full, step by step: substituting the ansatz into the Kolmogorov backward equation, separating variables, obtaining the Riccati ODE for B(τ), solving it, then obtaining A(τ) by integration).

Show the Gil-Pelaez inversion:
$$C = S_0 P_1 - K e^{-r\tau} P_2$$
$$P_j = \frac{1}{2} + \frac{1}{\pi} \int_0^\infty \mathrm{Re}\!\left[\frac{e^{-i\omega \ln K} \varphi_j(\omega)}{i\omega}\right] d\omega$$

**Boundary case verification panel (mandatory):**
- ξ → 0 (v constant): Heston → BSM. Verify numerically that RMSE vs BSM surface → 0.
- ρ → 0: smile becomes symmetric about ATM. Show on surface.
- κ → ∞: all maturities converge to the same vol √θ. Show long-end flattening.
- v₀ = θ: no term structure in short-dated vol. Surface is flat in T at ATM.

**Known failure mode:** The Heston model cannot reproduce very short-dated steep skews without extreme parameters (large ξ, ρ ≈ −1), which makes calibration unstable. This is the motivation for rough volatility models.

### 10C — Full Greeks Surface Puzzle

Render as 2×3 grid of Plotly heatmaps (strike vs maturity):
- **Vanna** = ∂²C/(∂S ∂σ) — sensitivity of Delta to vol, or equivalently of Vega to spot
- **Volga (Vomma)** = ∂²C/∂σ² — convexity of option price in vol
- **Charm** = ∂Δ/∂t — decay rate of Delta (important for overnight position risk)
- **Speed** = ∂Γ/∂S — rate of change of Gamma (third derivative w.r.t. S)
- **Color** = ∂Γ/∂t — decay rate of Gamma
- **Ultima** = ∂³C/∂σ³ — third vol derivative (rarely traded, useful for vol surface risk)

**Puzzle:** "A derivatives trader is long a 3-month 25-delta put struck at K = 95, S = 100, σ = 0.20, r = 0.03. Overnight, the market moves: ΔS = −3, Δσ = +0.02, Δt = 1/252. Compute the P&L using a full second-order Taylor expansion. Compare to P&L from Delta-only and Delta+Vega hedging."

Second-order expansion:
$$\Delta P \approx \Delta \cdot \Delta S + \tfrac{1}{2}\Gamma (\Delta S)^2 + \Theta \cdot \Delta t + \mathcal{V} \cdot \Delta\sigma + \text{Vanna} \cdot \Delta S \cdot \Delta\sigma + \tfrac{1}{2}\text{Volga} \cdot (\Delta\sigma)^2$$

Require the student to identify which term dominates for: (a) large spot move, small vol move; (b) large vol move, small spot move; (c) coordinated move (ΔS < 0, Δσ > 0, typical for equities).

### 10D — Vol Smile Dynamics Puzzle

**Puzzle:** "Explain the difference between sticky-strike and sticky-delta vol dynamics. Under which dynamic is delta hedging more expensive for a short gamma, short vega position? Derive the modified Delta under each assumption."

This must be derived, not stated:

Under sticky-strike: σ(K, T) is fixed as S moves. The option price C(S, σ(K)) depends on S only through the BSM formula, so:
$$\Delta^{\text{sticky-strike}} = \frac{\partial C}{\partial S}\Bigg|_{\sigma\text{ fixed}} = N(d_1)$$

Under sticky-delta: σ(K/S, T) is fixed as S moves. Since σ is now implicitly a function of S (through moneyness K/S), the modified Delta is:
$$\Delta^{\text{sticky-delta}} = \frac{\partial C}{\partial S}\Bigg|_{\Delta\text{fixed}} = N(d_1) + \frac{\partial C}{\partial \sigma} \cdot \frac{\partial \sigma}{\partial S}\Bigg|_{\text{const moneyness}}$$

Since ∂σ/∂S at constant moneyness = −(1/S)·(∂σ/∂(K/S))·(K/S), and for a negatively skewed surface (∂σ/∂(K/S) < 0), the additional term is positive. So sticky-delta Delta exceeds sticky-strike Delta for OTM puts in a negatively skewed market.

Implement a live simulation: show a short-put position being delta-hedged under both assumptions, with cumulative hedge P&L difference accumulating in real time. The student should observe that sticky-delta hedging is more expensive, quantified by the Vanna of the position.

---

## SECTION 11 — SUB-GAME: STOCHASTIC CALCULUS LAB

**Prerequisite:** T0.4 (Itô integral). Sub-puzzles have individual prerequisites per Section 5.

### 11A — Itô's Lemma Puzzle Engine

Generate parameterized puzzles at increasing difficulty. Must show the full bivariate tensor form in every solution:
$$df = \frac{\partial f}{\partial t}dt + \sum_i \frac{\partial f}{\partial x_i} dX_i + \frac{1}{2}\sum_{i,j} \frac{\partial^2 f}{\partial x_i \partial x_j} d[X_i, X_j]_t$$

Derive the Itô multiplication table from first principles:
- (dt)² = 0 — because dt is O(dt) and squaring gives O(dt²) which is negligible
- dt · dW_t = 0 — cross term is O(dt^{3/2})
- (dW_i)(dW_j) = ρᵢⱼ dt — this is the core non-trivial result, follows from the definition of quadratic variation

**Puzzle levels:**

Level 1 (MSc): f = X_t², dX_t = σ dW_t. Derive d(X_t²). Expected: d(X_t²) = 2X_t dX_t + σ² dt.

Level 2 (MSc/PhD): f = ln(S_t), dS_t = μS_t dt + σS_t dW_t. Derive d(ln S_t). Verify the solution S_t = S_0 exp((μ − σ²/2)t + σW_t).

Level 3 (PhD): f(X_t, t) = e^{αt} X_t where dX_t = −κX_t dt + σ dW_t (OU process). Derive d(e^{αt}X_t) and choose α to eliminate the drift, constructing the integrating factor.

Level 4 (PhD/Researcher): f(X_t, Y_t) = X_t Y_t where dX = μ_X X dt + σ_X X dW_1, dY = μ_Y Y dt + σ_Y Y dW_2, d[W_1, W_2] = ρ dt. Derive d(X_t Y_t) using bivariate Itô. Key term: ρ σ_X σ_Y X_t Y_t dt.

Level 5 (Researcher): f(S_t, v_t) where (S,v) follows Heston dynamics. Derive the PDE for a derivative F(S,v,t) using bivariate Itô applied to F, exploiting ⟨dW_1, dW_2⟩ = ρ dt, then impose absence of arbitrage to obtain the Heston PDE.

### 11B — Girsanov Theorem Module

**Three-part structure:**

Part I — Construction (must be fully derived, every line):

Define the Radon-Nikodym derivative process:
$$Z_t = \frac{dQ}{dP}\bigg|_{\mathcal{F}_t} = \exp\!\left(-\int_0^t \theta_s dW_s^P - \frac{1}{2}\int_0^t \theta_s^2 ds\right)$$

Verify Z is a P-martingale (using Itô's lemma on the exponential — show this derivation). This requires the Novikov condition: E^P[exp(½∫₀ᵀ θ²_s ds)] < ∞.

By Lévy's characterization theorem (state without proof, but cite): a process M_t is a Q-Brownian motion if and only if it is a Q-local martingale with quadratic variation [M,M]_t = t.

Show that W̃_t = W_t^P + ∫₀ᵗ θ_s ds satisfies both conditions under Q, hence is a Q-Brownian motion.

Part II — Application puzzle:
"A stock follows dS = μS dt + σS dW^P. The market price of risk is θ = (μ−r)/σ. Formally construct the measure Q via Girsanov's theorem and show that under Q, dS = rS dt + σS dW̃."

Part III — Deep insight (PhD/Researcher mode):
"Why does Girsanov's theorem fail for fractional Brownian motion with H ≠ ½? State the precise mathematical obstruction (fBm is not a semimartingale for H ≠ ½; the Girsanov theorem requires the semimartingale property). What is the Esscher transform analog for Lévy processes? When is it a valid substitute?"

### 11C — Feynman-Kac Module

**The canonical Level C derivation.** Show every step of the BSM derivation via Feynman-Kac:

Step 1 — State the theorem: if X_t satisfies dX = μ(X,t) dt + σ(X,t) dW under Q, and u(x,t) = E^Q[e^{-r(T-t)} Ψ(X_T) | X_t = x], then u satisfies the PDE:
$$\frac{\partial u}{\partial t} + \mu(x,t)\frac{\partial u}{\partial x} + \frac{1}{2}\sigma^2(x,t)\frac{\partial^2 u}{\partial x^2} - r u = 0, \quad u(x,T) = \Psi(x)$$

Step 2 — Apply to GBM under Q (μ = rS, σ = σS): obtain the BSM PDE.

Step 3 — Change variables: τ = T − t, x = ln(S/K), u(x,τ) = e^{rτ} C / K. Derive that u satisfies the heat equation: ∂u/∂τ = ½σ² ∂²u/∂x².

Step 4 — Solve the heat equation with initial condition u(x,0) = max(e^x − 1, 0) using the Green's function (Gaussian kernel): u(x,τ) = ∫ G(x−y, τ) · max(e^y − 1, 0) dy where G(z,τ) = (1/√(2πσ²τ)) exp(−z²/(2σ²τ)).

Step 5 — Split the integral at y = 0 (the strike boundary). Evaluate each piece using the complementary error function. Each integral reduces to a N(d₁), N(d₂) term. Show this algebra completely.

Step 6 — Transform back to original variables. Obtain C = S·N(d₁) − K e^{-rT}·N(d₂). Verify d₁ = (ln(S/K) + (r + σ²/2)T) / (σ√T).

---

## SECTION 12 — SUB-GAME: EXECUTION DESK (ALMGREN-CHRISS)

**Prerequisite:** T2.5 (HJB), T3.2 (risk-neutral pricing).

### 12A — Full Derivation (Level C)

The setup: a trader must liquidate Q shares over horizon [0, T]. Let q_t denote shares remaining (q_0 = Q, q_T = 0) and v_t = −dq_t/dt be the trading rate.

Price impact model (linear):
- Permanent impact: ∫₀ᵗ η |v_s| ds (moves the fundamental price permanently)  
- Temporary impact: γ v_t (additional cost per share at time t, reverts instantly)

The execution cost (implementation shortfall) is a random variable. Derive its mean and variance:
$$E[\text{Cost}] = \eta Q^2 / 2 + \gamma \int_0^T v_t^2 \, dt$$
$$\text{Var}[\text{Cost}] = \sigma^2 \int_0^T q_t^2 \, dt$$

Mean-variance objective (derive via calculus of variations, not stated):
$$\min_{\{v_t\}} \left[ \eta Q^2/2 + \gamma \int_0^T v_t^2 dt + \lambda \sigma^2 \int_0^T q_t^2 dt \right]$$

subject to ∫₀ᵀ v_t dt = Q. Apply the Euler-Lagrange equation (derive it from the first variation of the functional):
$$2\gamma \ddot{q}_t - 2\lambda\sigma^2 q_t = 0 \implies \ddot{q}_t = \kappa^2 q_t, \quad \kappa^2 = \lambda\sigma^2/\gamma$$

The general solution q_t = A sinh(κt) + B cosh(κt). Apply boundary conditions q_0 = Q, q_T = 0:
$$q_t^* = Q \cdot \frac{\sinh(\kappa(T-t))}{\sinh(\kappa T)}$$

Verify limiting cases:
- λ → 0 (risk-neutral): κ → 0, q* → Q(1 − t/T) — linear (VWAP-like)
- λ → ∞ (maximally risk-averse): κ → ∞, q* → Q·e^{−κt} — liquidate almost immediately

### 12B — Interactive Execution Simulation

The student sets a trading schedule (piecewise-linear path on a Plotly chart, draggable). Live simulation shows:
- Price path (GBM + real-time market impact)
- Running P&L vs VWAP benchmark
- Running P&L vs Almgren-Chriss optimal
- Implementation shortfall accumulating in real time
- Market impact footprint (visualize the price concession per trade)

Integrate with the Regime Detector: the regime can switch mid-execution. When it does, the optimal κ changes. The student must re-optimize in real time. Failure to adapt increases implementation shortfall visibly.

---

## SECTION 13 — SUB-GAME: PORTFOLIO ENGINE

**Prerequisite:** T0.5 (multivariate normal), T3.2.

### 13A — Black-Litterman (Full Bayesian Derivation, Level C)

Every step:

Prior: equilibrium returns Π = δ Σ w_mkt (reverse-optimize from market cap weights w_mkt, risk aversion δ, covariance Σ). The prior distribution: μ ~ N(Π, τΣ).

Views matrix P (k × n), view returns Q (k × 1), view uncertainty Ω (k × k diagonal): Pμ ~ N(Q, Ω).

Posterior: by Bayes' theorem with Gaussian conjugate priors (derive the update formula — do not state it):
$$\mu_{BL} = \left[(τΣ)^{-1} + P^T Ω^{-1} P\right]^{-1} \left[(τΣ)^{-1} \Pi + P^T Ω^{-1} Q\right]$$

Derive this by completing the square in the joint log-likelihood. Show every matrix algebra step. Show that as Ω → ∞ (no confidence in views), μ_BL → Π. As τ → 0 (no uncertainty in prior), μ_BL → μ_mkt. As Ω → 0 (absolute confidence in views), μ_BL → P⁻¹Q.

**Puzzle:** A fund has views that (1) Technology sector will outperform Utilities by 3% (confidence σ_v = 2%); (2) Healthcare will return 8% absolutely (confidence σ_v = 4%). Starting from CAPM equilibrium with 5 assets, derive the BL posterior and compare the optimal portfolio to the pure MV optimal. Quantify why BL produces a more stable, less extreme portfolio.

### 13B — CVaR Optimization (Rockafellar-Uryasev LP)

Derive CVaR as a coherent risk measure:
$$\text{CVaR}_\alpha(X) = -\frac{1}{1-\alpha} \int_\alpha^1 \text{VaR}_u(X) \, du = E[-X \mid X \leq -\text{VaR}_\alpha]$$

Prove subadditivity: CVaR_α(X+Y) ≤ CVaR_α(X) + CVaR_α(Y) (this is the key coherence property that VaR lacks — show a counterexample where VaR violates it).

Derive the Rockafellar-Uryasev LP reformulation:
$$\text{CVaR}_\alpha(\mathbf{w}) = \min_{\zeta \in \mathbb{R}} \left\{ \zeta + \frac{1}{1-\alpha} \frac{1}{S} \sum_{s=1}^S \max(-\mathbf{w}^T \mathbf{r}_s - \zeta, 0) \right\}$$

Show that introducing auxiliary variables u_s = max(−w^T r_s − ζ, 0) converts this to a linear program (LP). State the LP explicitly with constraints.

Implement a small LP solver (simplex method) in vanilla JS for this problem (n ≤ 10 assets, S ≤ 500 scenarios — dimensionally manageable in-browser).

---

## SECTION 14 — REGIME DETECTION ENGINE

**Prerequisite:** T4.5. This is the most technically demanding module.

### The Setup

The student is dropped into a live synthetic market, updated every 500ms to create a real-time feel.

**Observable statistics panel (always visible):**
- Price chart (last 200 ticks, candlestick or OHLC)
- Rolling 20-tick realized volatility (annualized)
- Bid-ask spread (synthetic, regime-dependent)
- Order flow imbalance: Σ(buy_vol − sell_vol) / Σ(total_vol)
- Return autocorrelation: lag-1, lag-5, lag-10
- Tail statistics: rolling skewness, excess kurtosis of last 50 returns
- **Unlockable (requires T3.5 completion):** Implied vol term structure, vol surface

### The Five Regimes

**REGIME I — GBM Trending:**
$$dS = \mu S \, dt + \sigma S \, dW, \quad \mu = 0.15\text{ p.a.}, \quad \sigma = 0.15 \text{ p.a.}$$
Signature: near-zero autocorrelation, near-zero excess kurtosis, symmetric returns, low bid-ask spread.

**REGIME II — Ornstein-Uhlenbeck Mean-Reverting:**
$$dS = \kappa(\theta - S) \, dt + \sigma \, dW, \quad \kappa = 5\text{ p.a.}, \quad \theta = S_0, \quad \sigma = 0.20$$
Signature: negative lag-1 autocorrelation (mean-reversion signal), narrow price range, moderate vol.

**REGIME III — Merton Jump-Diffusion:**
$$dS = (\mu - \lambda \bar{k}) S \, dt + \sigma S \, dW + S \, dJ, \quad \lambda = 3\text{ yr}^{-1}, \mu_J = -0.04, \sigma_J = 0.05$$
Signature: very high excess kurtosis (>3), negative skewness, rare large negative moves, vol clustering after jumps.

**REGIME IV — Heston Stochastic Vol:**
$$dS = r S \, dt + \sqrt{v_t} S \, dW_1, \quad dv_t = \kappa(\theta - v_t)\,dt + \xi\sqrt{v_t}\,dW_2, \quad \rho = -0.7$$
Signature: time-varying realized vol, vol-of-vol visible in rolling σ, negative spot-vol correlation (σ spikes when S drops), vol clustering without individual jumps.

**REGIME V — Hamilton Markov Switching (Regimes I ↔ III):**
Transition matrix: P = [[0.95, 0.05], [0.20, 0.80]]. Expected duration: Regime I → 20 ticks; Regime III → 5 ticks.
Signature: alternating calm and turbulent periods, detectable via EM algorithm on return variance sequence.

### Mid-Puzzle Regime Transitions (PhD/Researcher Mode)

At times drawn from a Poisson process with λ = 0.5 per hour of simulated time, the engine switches regime without announcement. Implement the switch as a smooth transition (linear interpolation of parameters over 10 ticks to avoid obvious discontinuities).

The student must detect the transition from the statistics panel — the pattern to look for is a sudden change in autocorrelation structure, a shift in realized vol, or a change in the kurtosis regime.

**Researcher Mode Twist:** With probability 30%, the market is generated from a mixture model: S_t simultaneously draws contributions from two regimes (randomly time-varying mixture weight). This is technically un-identifiable as a pure regime and the correct answer is "UNIDENTIFIABLE — this is a stochastic mixture, not a pure SDE regime." Students who correctly identify this and state why (the mixture model is not a Markov process on the state space of identified regimes) receive maximum points.

### Student Task (Multi-Step)

1. Observe for minimum 50 ticks. Form a hypothesis.
2. Submit regime identification (select from 5 + textbox for SDE description).
3. Calibrate parameters using moment matching: match the first 4 moments of the return distribution to the theoretical moments of your proposed SDE. Sliders for each parameter.
4. Based on calibration, compute the optimal hedge for a given options position (the platform provides a specific position — e.g., "short 100 straddles, Δ-neutral at entry").
5. Execute the hedge over the next 50 ticks. Real-time P&L tracked.

**Scoring:** (a) Regime identification: 40 points (binary for pure regimes, partial credit for mixture identification); (b) Parameter RMSE: up to 30 points; (c) Hedge P&L vs. theoretical optimal: up to 30 points.

---

## SECTION 15 — RESEARCH MODE & CONJECTURE JOURNAL

### Interface

Three-pane layout within the Research Mode section:
- Left: conjecture input, approach selector, submit button
- Center: live derivation / simulation output panel
- Right: conjecture journal log

**Conjecture input:**
```
[TEXT AREA — State your conjecture or open question]
Approach: [○ Analytical first] [○ Simulation first] [○ I'll choose each step]
[SUBMIT CONJECTURE]
```

### Workflow

On submission:
1. Classify conjecture as: (a) known result, (b) known false, (c) open problem, (d) trivially true, (e) related to open problem.
2. Display classification badge immediately.
3. For "Analytical first": begin step-by-step derivation, render KaTeX at each step, pause at decision points asking "Which direction do you want to proceed: [option A] or [option B]?"
4. For "Simulation first": generate synthetic simulation to probe numerically. Show Plotly result. Offer to proceed analytically.
5. For "related to open": flag explicitly with citation. E.g.: *"Your conjecture about the convergence rate of the SABR smile as ξ → 0 is related to Hagan et al. (2002) SABR approximation accuracy, and more precisely to the Obloj (2008) corrections. The exact convergence rate in terms of the Hagan approximation error is an active area of research."*

### Conjecture Journal

Persist in localStorage (fallback: in-memory). Schema:

```javascript
{
  id: crypto.randomUUID(),
  timestamp: new Date().toISOString(),
  conjecture: String,
  approach: 'analytical' | 'simulation' | 'hybrid',
  status: 'open' | 'proven' | 'disproven' | 'related_to_open' | 'trivial',
  derivation: String,    // HTML string with KaTeX rendered
  simulationResult: {},  // Plotly figure data
  relatedPapers: [{ authors, title, journal, year }],
  studentNotes: String   // editable free-text, persisted
}
```

Render as a research log: terminal-style dark panel, amber timestamps, status badges (PROVEN in green, DISPROVEN in red, OPEN in amber, RELATED in purple, TRIVIAL in muted). Each entry is expandable to show the full derivation.

### Pre-Loaded Starter Conjectures

Display these as clickable prompts in the empty state of the journal:

1. "Does the Heston implied vol smile flatten as ξ → 0? What is the convergence rate?"
2. "Is sticky-delta a better empirical description of S&P 500 vol dynamics than sticky-strike?"
3. "What is the mathematical connection between the Almgren-Chriss optimal trajectory and the solution to the heat equation?"
4. "Does CVaR minimization always produce a less diversified portfolio than variance minimization when returns are heavy-tailed?"
5. "Under what conditions does the Black-Litterman posterior covariance lead to lower out-of-sample variance than the sample covariance MV portfolio?"

---

## SECTION 16 — CFA TRACK (SEPARATE CURRICULUM)

Access via sidebar "CFA TRACK." Completely separate navigation from the main games. Has its own progression, mapped explicitly to CFA curriculum.

**Level selector:** L1 | L2 | L3 tabs at the top.

Each topic has four panels:
1. **EXAM VIEW** — what the CFA exam actually tests (concise, exam-facing, with practice questions)
2. **DEEP DIVE** — link to the corresponding platform module showing the full mathematical treatment
3. **EXAM QUESTIONS** — 3-5 CFA-style item set questions with explanations that go beyond what the exam requires
4. **WHAT THE EXAM OMITS** — the intellectual honesty section; what the simplified exam treatment hides

**CFA L1:**

R57 — Basics of Derivative Pricing:
- Exam: no-arbitrage bounds, put-call parity, forward pricing
- Deep dive: derive put-call parity from the law of one price (not just state it)
- What the exam omits: put-call parity fails for American options; the no-arbitrage assumption requires frictionless markets and continuous trading

R58 — Black-Scholes-Merton:
- Exam: BSM formula, inputs, assumptions
- Deep dive: full Feynman-Kac derivation in Stochastic Lab
- What the exam omits: BSM assumes constant vol (the vol smile violates this), continuous hedging (in practice discrete hedging introduces gamma P&L), no jumps (in equities, jumps are empirically significant)

R59 — Option Greeks:
- Exam: Delta, Gamma, Theta, Vega, Rho definitions and signs
- Deep dive: full Greeks surface including Vanna, Volga, Charm in Derivatives Lab
- What the exam omits: second-order Greeks are traded; a vol trader's P&L is dominated by Vanna and Volga, not first-order Greeks

**CFA L2:**

R29 — Credit Default Swaps:
- Exam: CDS mechanics, spread interpretation, credit event
- Deep dive: Merton structural model — derive the credit spread from the option analogy (equity = call on firm assets, debt = risk-free bond minus put)
- What the exam omits: CDS spreads reflect both default probability and recovery rate uncertainty; the CDS-bond basis can be significantly non-zero due to funding, specialness, and liquidity effects

R38 — Valuation of Contingent Claims:
- Exam: binomial trees, BSM extensions, exotic option types
- Deep dive: barrier options (reflection principle derivation), Asian options (arithmetic average — no closed form, derive the Turnbull-Wakeman approximation)
- What the exam omits: exotic options are path-dependent — they cannot be priced by static replication alone and require dynamic hedging with the full SDE

R39 — Volatility Smiles:
- Exam: implied vol, smile shape, put-call parity relationship
- Deep dive: full vol surface in Derivatives Lab, Heston calibration
- What the exam omits: the vol smile is not just an empirical curiosity — it represents risk-neutral information about the distribution of returns, including fat tails and negative skewness

**CFA L3:**

R28 — Asset Allocation with Real-World Constraints:
- Exam: mean-variance, constraints, liability-relative optimization
- Deep dive: Black-Litterman full derivation in Portfolio Engine
- What the exam omits: the sample covariance matrix is a terrible estimator for portfolio optimization (Ledoit-Wolf shrinkage exists for a reason); BL is not just a "views" model — it is a proper Bayesian regularization

R31 — Risk Management for Portfolios:
- Exam: VaR, stress testing, scenario analysis
- Deep dive: CVaR optimization via LP in Portfolio Engine
- What the exam omits: VaR is not a coherent risk measure and can penalize diversification; CVaR is the industry standard for trading books under FRTB

R34 — Derivatives and Currency Management:
- Exam: option strategies, vol surface interpretation, swaption basics
- Deep dive: Heston model, full Greeks surface, smile dynamics puzzle
- What the exam omits: swaption pricing requires an interest rate model (LMM, Hull-White) — BSM applied to swaptions assumes constant interest rates, which is inconsistent

R37 — Fixed-Income Active Management:
- Exam: duration, key rate duration, yield curve strategies
- Deep dive: [STUBBED — links to Fixed Income section "COMING SOON"]
- What the exam omits: convexity of long-dated bonds is substantial and generates positive carry in a low-vol environment (convexity bias in swap pricing)

---

## SECTION 17 — CODING TRACK

### Environment

In-browser code editor: styled `<textarea>` with monospace font, line numbers (CSS counter-based), syntax highlighting via highlight.js applied on a read-only mirror div for display. Two panels: edit panel (left) and output panel (right). "RUN" button loads Pyodide and executes Python. For C++ puzzles: display-only with highlight.js, no execution — students submit their bug identification in a text field.

**Pyodide loading:** Show an amber loading spinner ("LOADING PYTHON RUNTIME...") with a progress indicator. On failure, fall back to a pre-built JavaScript test harness that checks the same logical assertions.

### Tier 1 — Implement from Formula

Formula given (KaTeX), function signature given, 10 test cases provided (including boundary cases).

**T1-P1: BSM Option Pricer**
```python
def bsm_call(S: float, K: float, T: float, r: float, sigma: float) -> float:
    """
    Returns the Black-Scholes-Merton price of a European call option.
    S: spot price, K: strike, T: time to expiry (years),
    r: risk-free rate, sigma: annualized vol
    """
    pass
```
Test cases must include: T→0 (convergence to intrinsic value), σ→0 (also intrinsic), K→0 (C→S), K→∞ (C→0), deep ITM (C≈S−Ke^{-rT}), deep OTM (C≈0).

**T1-P2: Euler-Maruyama SDE Discretization**
```python
def euler_maruyama(mu_fn, sigma_fn, X0, T, N, n_paths, seed=42):
    """
    Simulate N_paths of an Itô SDE: dX = mu(X,t)dt + sigma(X,t)dW
    using Euler-Maruyama with N time steps over [0,T].
    Returns: array of shape (n_paths, N+1)
    """
    pass
```
Test: apply to GBM, verify E[S_T] = S_0 e^{μT} and Var[S_T] = S_0² e^{2μT}(e^{σ²T} − 1) via Monte Carlo with 100,000 paths.

**T1-P3: Heston Characteristic Function**
Implement φ(ω) = E^Q[e^{iω ln S_T}] using the Albrecher et al. (2007) formulation (specify the exact formula — with the rotation-count fix — in the puzzle statement).

**T1-P4: CVaR via Rockafellar-Uryasev**
```python
def cvar_mc(weights, returns, alpha=0.95):
    """
    Compute CVaR_alpha of portfolio returns w @ r using the 
    Rockafellar-Uryasev formula via Monte Carlo.
    weights: (n,), returns: (S, n) matrix of scenario returns
    """
    pass
```

### Tier 2 — Debug the Broken Code

**T2-P1 (Python): OU Process — Wrong Mean Reversion Direction**
```python
# BUG: The mean reversion is pulling AWAY from theta, not toward it
def simulate_ou(theta, kappa, sigma, X0, T, N):
    dt = T / N
    X = np.zeros(N+1)
    X[0] = X0
    for i in range(N):
        dW = np.sqrt(dt) * np.random.randn()
        X[i+1] = X[i] - kappa * (theta - X[i]) * dt + sigma * dW  # BUG HERE
    return X
```
*The bug: the sign is wrong. It should be +kappa*(theta-X[i])*dt. The −sign causes the process to explode away from θ. A student who simply runs the code will see explosive paths rather than stationary oscillations. This is a meaningful mathematical error, not a typo.*

**T2-P2 (Python): Delta Hedge — Look-Ahead Bias**
```python
# BUG: Hedge is computed using the NEXT period's price (look-ahead)
def delta_hedge_pnl(S_path, K, T, r, sigma):
    n = len(S_path)
    dt = T / n
    pnl = 0.0
    for i in range(n-1):
        t = i * dt
        delta = bsm_delta(S_path[i+1], K, T-t, r, sigma)  # BUG: S[i+1]
        pnl += delta * (S_path[i+1] - S_path[i])
    return pnl
```
*The bug: delta should use S_path[i] (current price), not S_path[i+1] (next price). Using the next price introduces look-ahead bias — the hedge ratio "knows" where the stock will go.*

**T2-P3 (Python): Monte Carlo — Missing Cholesky for Correlated Normals**
```python
# BUG: Generates independent normals instead of correlated (rho = -0.7)
def heston_mc(S0, v0, kappa, theta, xi, rho, r, T, N, n_paths):
    dt = T / N
    S = np.full(n_paths, S0)
    v = np.full(n_paths, v0)
    for _ in range(N):
        Z1 = np.random.randn(n_paths)
        Z2 = np.random.randn(n_paths)           # BUG: should be rho*Z1 + sqrt(1-rho^2)*Z2
        v = np.maximum(v + kappa*(theta-v)*dt + xi*np.sqrt(v*dt)*Z2, 0)
        S = S * np.exp((r - 0.5*v)*dt + np.sqrt(v*dt)*Z1)
    return S
```
*The bug: Z2 must be ρZ₁ + √(1−ρ²)Z₂ to achieve the specified correlation. With ρ = −0.7 (typical for equity), this error eliminates the negative spot-vol correlation, producing a symmetric smile instead of a negatively skewed one.*

**T2-P4 (Python): CVaR Tail Direction Error**
```python
# BUG: Taking the wrong tail (profit tail, not loss tail)
def compute_cvar(portfolio_returns, alpha=0.95):
    var = np.percentile(portfolio_returns, alpha * 100)   # BUG: should be (1-alpha)*100
    tail = portfolio_returns[portfolio_returns > var]      # BUG: should be < var
    return -np.mean(tail)
```

**T2-C1 (C++): BSM Pricer — Integer Overflow in Normal CDF**
```cpp
// BUG: n_steps is int, n_steps * n_steps overflows for large inputs
double normal_cdf_approx(double x) {
    int n_steps = 1000;
    double sum = 0.0;
    double dx = (x + 10.0) / n_steps;
    for (int i = 0; i < n_steps; ++i) {
        double xi = -10.0 + i * dx;
        sum += std::exp(-xi*xi/2.0) * dx;   
    }
    return sum / std::sqrt(2.0 * M_PI);
    // SECONDARY BUG: this is a left-tail integral from -10 to x,
    // but dx is computed incorrectly — (x+10)/n_steps, not 20/n_steps
}
```

**T2-C2 (C++): Order Book — O(N) Lookup Instead of O(log N)**
```cpp
// BUG: Using std::vector instead of std::map for price level lookup
// This gives O(N) find() instead of O(log N) via red-black tree
struct OrderBook {
    std::vector<std::pair<double, int>> bids;   // BUG: should be std::map<double,int>
    
    void add_bid(double price, int quantity) {
        auto it = std::find_if(bids.begin(), bids.end(),
            [price](const auto& p){ return p.first == price; });
        if (it != bids.end()) it->second += quantity;
        else bids.push_back({price, quantity});
    }
    // For 10^6 order book updates, this is ~1000x slower than a map-based solution
};
```

### Tier 3 — Implement from Scratch

**T3-P1:** "Implement a Heston option pricer. You know the dynamics. Derive the characteristic function. Implement it. Calibrate to the provided synthetic vol surface. Achieve RMSE < 0.3 vol points across all strikes and maturities."

**T3-P2:** "Implement the Almgren-Chriss optimal execution algorithm. Starting from the cost functional stated in the problem, derive the optimal trajectory using calculus of variations. Implement the trajectory. Benchmark against a TWAP schedule on 1000 simulated price paths."

**T3-P3:** "Implement a regime-detection filter for a hidden Markov model with 2 regimes (Hamilton filter). Given a price path, output the probability vector P(regime = j | observations through t) at each timestep."

### Production Readiness Layer (Post-Tier-3)

After each Tier-3 completion, display a "CONSTRAINT CHANGE" alert:
- Timer starts: PhD = 15 minutes, Researcher = 8 minutes
- A production constraint has changed (examples below)
- Student must refactor their solution to accommodate it

Example constraint changes:
- Post-BSM: "Vol surface update: the risk manager now requires the pricer to handle discrete dividends (known cash amount D at time t_D < T). Refactor."
- Post-Almgren-Chriss: "The exchange has introduced a new rule: minimum lot size = 1000 shares. Your optimal trajectory must snap to the nearest multiple of 1000. Quantify the sub-optimality loss."
- Post-CVaR: "Regulatory change: CVaR must be computed at both 95% and 99% simultaneously, and the portfolio must satisfy both constraints. Refactor the LP formulation."
- Post-Heston calibration: "Vol spike: parameters are now stale. Build an online re-calibration routine that updates every 50 new option trades, using Levenberg-Marquardt warm-started from the previous solution."

---

## SECTION 18 — BOSS PUZZLES

One per track. Research-grade. Only 2 hints available. Solution hidden behind a `[REVEAL SOLUTION]` button with confirmation dialog: *"Revealing a known solution closes independent exploration. Your own solution — even if incomplete — is more valuable. Continue anyway?"*

Boss nodes in the skill tree have a pulsing purple glow. No XP awarded for using hints on boss puzzles.

**BOSS-1 — Derivatives (T4.2):**
"Calibrate a rough Bergomi model (with Hurst exponent H ≈ 0.1, as per Bayer, Friz, Gatheral 2016) to an S&P 500-style vol surface using at most 200 Monte Carlo paths per smile point. You must justify your variance reduction technique (control variate, importance sampling, or other) and prove the bias-variance tradeoff of your approach. Target: max absolute error < 1.0 vol point."

**BOSS-2 — Stochastic Calculus (T4.2):**
"Fractional Brownian motion with H ≠ ½ is not a semimartingale, which means the standard Girsanov theorem does not apply. (1) Prove that fBm is not a semimartingale for H ≠ ½. (2) Construct a market model driven by fBm and show it either admits arbitrage or requires a non-standard pricing framework. (3) Propose a regularization (e.g., mixed model, rough vol limit) that restores well-posedness. This is an open research area — your answer will be evaluated for logical consistency, not for being 'correct.'"

**BOSS-3 — Execution (T3.6):**
"Design an optimal execution algorithm that adapts to real-time regime switches (between the 5 regimes in the Regime Detector). Prove that your algorithm converges to the Almgren-Chriss optimal within each pure regime. Characterize the expected performance loss at regime transition points in terms of the model parameters and the transition detection lag. Implement it in the Execution Desk simulator."

**BOSS-4 — Portfolio (T3.7/T3.8):**
"Prove or disprove the following conjecture: the Black-Litterman posterior covariance matrix, when substituted for the sample covariance in a mean-variance optimizer, always produces a portfolio with lower out-of-sample variance than the sample-covariance MV portfolio — over any investment horizon T and any number of assets n. State the precise distributional assumptions required. If the conjecture is false, construct a counterexample."

**BOSS-5 — Open Research:**
"The Rough Bergomi model of Bayer, Friz, Gatheral (2016) fits short-dated vol smiles remarkably well. However, it has no known closed-form characteristic function, making pricing slow. Propose and implement a hybrid pricing approach: use an asymptotic expansion for strikes near ATM (where you can derive the expansion from the model's small-time asymptotics) and a control-variate Monte Carlo for far OTM strikes. Target: price a European call for any (K, T) in under 100ms with absolute error < 0.5 vol points."

---

## SECTION 19 — STUBBED SECTIONS

The following sections must have full UI — complete with realistic layouts, nav items, and module descriptions — but render a "COMING SOON" panel instead of functional content:

**Fixed Income:**
Topics to display as locked: HJM Framework, Affine Term Structure (Vasicek, CIR), LIBOR Market Model, OIS Dual-Curve Bootstrapping, Merton Credit Model, MBS Prepayment Modeling, Interest Rate Swaption Pricing.

**Factor Research:**
Topics to display as locked: Barra-Style Risk Model, PCA Factor Extraction, IC/IR Alpha Decay Framework, Kalman Filter for Latent Factors, Cointegration and Error-Correction, Regime Detection via HMM (separate from the main Regime Detector).

**Stub UI:** Show the section with a header, a description of what the module will contain, a list of prerequisite topics with their current lock/unlock status, and an amber banner:
```
┌─────────────────────────────────────────────────────┐
│  MODULE UNDER DEVELOPMENT                           │
│  Estimated availability: Complete Tier 3 in         │
│  Stochastic Lab to unlock this module.              │
│  Prerequisites: [T4.3] HJM Framework, [T4.4] LMM   │
└─────────────────────────────────────────────────────┘
```

---

## SECTION 20 — ERROR PREVENTION RULES

Read and implement every one before writing a single line of computational code.

**Numerical:**
- All floating-point comparisons: use ε = 1e-10 tolerance, never strict equality
- All matrix inversions: check condition number (cond > 1e12 → display warning "ILL-CONDITIONED MATRIX: results may be numerically unreliable")
- All Monte Carlo: use antithetic variates by default (generate Z and −Z, average payoffs) for variance reduction
- All SDE simulation: use exact solution where available (GBM: exact log-normal; OU: exact Gaussian). Use Euler-Maruyama only when no exact solution exists
- Heston CF: implement the Albrecher et al. (2007) rotation-count fix for the complex logarithm branch discontinuity — never use the original Heston (1993) formulation for long maturities or extreme parameters
- Plotly vol surface: clamp implied vol values to [0.01, 3.00] before rendering to prevent axis scale explosions when parameters are extreme
- KaTeX: wrap all renderMathInElement calls in a try-catch; log failures silently, never break the UI

**UI:**
- All Plotly charts: `{ responsive: true }` in config, `{ autosize: true }` in layout
- All slider oninput callbacks: debounce at 150ms using a closure-based debouncer
- All KaTeX rendering: call after DOM insertion (not before), in a requestAnimationFrame callback
- No setTimeout for layout timing: use ResizeObserver
- Regime detector updates (every 500ms): implement via setInterval, clear the interval on navigation away from the section
- Web Worker for MC: transfer Float64Arrays via transferable objects, not structured clone

**State:**
- All student state mutations: call saveState() synchronously after every mutation
- localStorage unavailable: catch the SecurityError, set a flag, show a single persistent banner (never repeat the warning)
- Attempt history: append-only array, never splice or modify existing entries
- Puzzle state: when a student navigates away mid-puzzle, serialize the current attempt to state before unmounting

**Code display:**
- All code blocks: call `hljs.highlightElement(codeBlock)` after DOM insertion
- Never escape HTML manually: use textContent for untrusted text, innerHTML only for known-safe KaTeX or highlight.js output
- Pyodide: terminate worker and re-initialize if execution exceeds 10 seconds (runaway loop protection)

---

## SECTION 21 — FINAL BUILD INSTRUCTIONS

Build the above as a single, complete, self-contained HTML file. Every section described must be either fully implemented or explicitly stubbed with a realistic, styled UI.

**Prioritize in this strict order:**
1. Correctness of all mathematics — Rules 1 and 2 are absolute
2. Error-free, executable JavaScript
3. Complete misconception detection and hint ladder for all implemented puzzles
4. Visual polish (Bloomberg-academic aesthetic as specified)
5. Completeness of features

**If output length requires abbreviation:**
- Abbreviate CSS (use shorthand, combine selectors)
- Abbreviate repetitive puzzle structures (implement 2 of 4 puzzles fully, stub the rest with the same structure)
- NEVER abbreviate mathematical derivations
- NEVER abbreviate the hint ladder content
- NEVER abbreviate the misconception database

**Opening sequence on first load:**
1. Platform name "QUANTTUTOR" animates in (amber monospace, character by character, 50ms per char)
2. Tagline: "GRADUATE-LEVEL QUANTITATIVE FINANCE — THEORY TO PRACTICE"
3. Difficulty selector: MSc / PhD / Researcher (PhD pre-selected)
4. "ENTER" button navigates to HOME / Skill Tree

**The platform is ready when:** A PhD student in mathematical finance can sit down, navigate to the Heston calibration puzzle, attempt it, receive meaningful misconception feedback on their specific error, work through the 5-hint ladder, read the full solution with every derivation step rendered in KaTeX, and immediately connect that knowledge to the coding implementation in the Coding Track — all within a single browser session, with no external dependencies other than the CDN libraries loaded on startup.

---

*End of QUANTTUTOR Master System Prompt — Version 1.0*
*Target model: Claude Opus / GPT-4o / Gemini Ultra or equivalent frontier model*
*Estimated output: 15,000 – 25,000 lines of HTML/CSS/JS*
