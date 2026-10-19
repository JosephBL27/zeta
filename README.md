# ZETA

> **This is the original prototype. ZETA Coach replaces it:**
> [website](https://josephbl27.github.io/zeta-coach/) (runs in your browser, nothing to install),
> [latest release](https://github.com/JosephBL27/zeta-coach/releases/latest) (extension zips, loaded by hand) and
> [source](https://github.com/JosephBL27/zeta-coach).
> Free, no account, no API key.

**Prototype case study:** [josephbl27.github.io/#zeta](https://josephbl27.github.io/#zeta), part of [my portfolio](https://josephbl27.github.io/).

**Live prototype dashboard: [https://josephbl27.github.io/demos/zeta/](https://josephbl27.github.io/demos/zeta/)**

The prototype is a Chrome extension and a dashboard for [Zetamac](https://arithmetic.zetamac.com/),
the 120-second mental-math drill used in trading-interview prep. The extension
times every single problem I answer, and the dashboard decides what I should
drill next. It holds 328 runs and 15,293 individually timed questions.

![Dashboard first view: headline counts, a day picker and the day's plan](docs/screenshots/dashboard-day-plan.webp)

## Why

Zetamac only tells you a final score. A score of 60 says nothing about whether
you are slow on ×7, on division by 8, or on subtraction with a borrow. I wanted
to see each problem, then train the specific families that are actually slow.

## How it works (the prototype)

*This section describes the prototype only. ZETA Coach no longer works this way:
it saves every question without copy and paste, and it picks focus problems with
different rules, so step 4 no longer applies. Do not follow this section as
current advice.*

1. **The extension watches the page.** A content script observes the problem
   text and the answer box, and timestamps each keystroke. When the problem
   changes, it saves total time, time to first digit, typing time and
   corrections. It never types into the answer box, never calls `eval`, and does
   not change Zetamac's problem generator. It requests no extension permissions.
2. **Every problem gets a family.** 26 families, such as ×2 through ×12, ÷2
   through ÷12, addition with a carry, subtraction with a borrow, plus a
   magnitude bucket.
3. **A run exports as JSON** (`zetamac-trial-log-v1`), by clipboard or download,
   and is appended to the running database in
   [data/zetamac_running_database.json](data/zetamac_running_database.json).
4. **The dashboard gates the evidence.** A family is called weak only after 15
   observations across 2 runs show it at least 1.2 times slower than its
   operation's median. Training focus changes only at a scheduled review after
   three mixed runs, so one noisy run cannot redirect practice.

![Benchmark progression](docs/screenshots/benchmark-progression.webp)

![Per-operation timing and the evidence gates](docs/screenshots/evidence-gates.webp)

## Run it (the prototype)

These steps run the prototype, which stays here as a record. To use ZETA Coach,
start from the links at the top of this page.

- **Extension:** open `chrome://extensions`, turn on Developer mode, click
  **Load unpacked** and pick the `extension/` folder. Then open
  arithmetic.zetamac.com and play normally. Click **Reset / New Trial** before
  each run, and **Copy trial log** or **Download JSON** after it.
- **Dashboard:** open [dashboard/index.html](dashboard/index.html) in a browser.
  It is one self-contained file with my data built in.

ZETA is an independent tool and is not affiliated with Zetamac.

Joseph Blumberg · josephblumberg325@gmail.com
