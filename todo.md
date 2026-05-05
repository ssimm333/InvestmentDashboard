# Trading 212 Pie Dashboard — Build Spec

> AI agent instructions for building a full-stack portfolio pie dashboard.
> Work through each stage in order. Each task is atomic and testable.

---

## Stack assumptions
- Frontend: React + Vite + Tailwind CSS
- Data: Yahoo Finance API (via `yahoo-finance2` npm package — no API key needed)
- State: React `useState` / `useReducer` (no backend required)
- Charts: Chart.js via `react-chartjs-2`
- Output: Single-page app, deployable to GitHub Pages or Vercel

---

## Stage 1 — Instrument import

- [ ] Create an `InstrumentSearch` component with a text input
- [ ] On input change, filter a local list of common instruments (ticker + name + type + dividend yield) — seed with at least 30 entries covering stocks and ETFs
- [ ] Render a dropdown of up to 6 matching results below the input
- [ ] On result click, add the instrument to a `selected` array in global state (max 50)
- [ ] Render selected instruments as dismissible tags with a colour dot (cycle through 10 preset colours)
- [ ] Show a metric card: instruments added / remaining slots
- [ ] Disable the "Continue" button if `selected` is empty
- [ ] Close the dropdown on outside click
- [ ] Prevent duplicate additions

---

## Stage 2 — Weight allocation

- [ ] Create a `WeightAllocator` component that receives `selected` instruments
- [ ] Render one row per instrument: ticker, full name, number input (0–100, step 0.5), coloured progress bar, remove button
- [ ] On input change, update `weights` map in state and re-render the bar width
- [ ] Show a live total badge: green if total === 100%, amber if under, red if over
- [ ] Show metric cards: allocated %, remaining %, instrument count
- [ ] Add a "Distribute evenly" button that sets each weight to `100 / n` (round to 1 dp, give remainder to first instrument)
- [ ] Disable the "Continue" button unless total is within ±0.1% of 100
- [ ] Allow removing instruments from this screen (update both `selected` and `weights`)

---

## Stage 3 — Historical charts

- [ ] Create a `HistoricalCharts` component
- [ ] Add a time range selector: 1Y, 3Y, 5Y, 10Y (default 5Y)
- [ ] On mount (and on range change), fetch historical price data for each ticker using `yahoo-finance2` — use the `historical` method with `period1` derived from the selected range
- [ ] Normalise all price series to 100 at the start date for a fair comparison
- [ ] Render a combined line chart (Chart.js) showing all instruments on one canvas — one line per instrument, using the same colour palette as stage 1
- [ ] Render individual sparkline cards below — one per instrument, showing its own price history with min/max annotations
- [ ] Add a loading skeleton while data is fetching
- [ ] Handle fetch errors gracefully (show a warning badge on failed tickers, continue with the rest)
- [ ] Add a toggle: "Show individual" / "Show combined only"

---

## Stage 4 — Dividend forecast

- [ ] Create a `DividendForecast` component
- [ ] For each instrument, render an input: "Shares owned" (number, default 0)
- [ ] Pull trailing annual dividend per share from `yahoo-finance2` (`quoteSummary` → `summaryDetail.dividendRate`)
- [ ] Calculate per-instrument annual dividend income: `shares × dividendRate`
- [ ] Calculate total annual and monthly income across all instruments
- [ ] Show a summary table: ticker | shares | div/share | annual income | % of total income
- [ ] Show metric cards: total annual dividend income, monthly income, portfolio yield %
- [ ] Render a bar chart of dividend income by instrument
- [ ] Add a DRIP toggle (Dividend Reinvestment): when on, compound the dividend income annually over a user-set horizon (1–30 years) and render a projected cumulative income line chart
- [ ] Add a "projected value" input: let the user enter a target monthly income and back-calculate the total capital required at current yield

---

## Stage 5 — Navigation & polish

- [ ] Add a 4-step progress bar at the top: "Import → Weights → Charts → Dividends" with done/active/pending states
- [ ] Persist state to `localStorage` so a refresh doesn't lose the portfolio
- [ ] Add an "Export portfolio" button on stage 4 that downloads a CSV: ticker, name, weight, shares, annual dividend income
- [ ] Add a "Reset" button that clears all state and returns to stage 1
- [ ] Ensure all components are responsive down to 375px width
- [ ] Dark mode support via Tailwind `dark:` classes (respect OS preference)
- [ ] Add empty state illustrations for each stage when no data is present

---

## File structure (suggested)

```
src/
  components/
    StepBar.jsx
    InstrumentSearch.jsx
    WeightAllocator.jsx
    HistoricalCharts.jsx
    DividendForecast.jsx
    MetricCard.jsx
    Sparkline.jsx
  data/
    instruments.js       # seed list of 30+ instruments with ticker, name, type, divYield
  hooks/
    useYahooFinance.js   # wrapper around yahoo-finance2 fetch logic
    usePortfolioState.js # centralised state + localStorage persistence
  App.jsx
  main.jsx
```

---

## Acceptance criteria

- [ ] A user can add 1–50 instruments and assign weights summing to exactly 100%
- [ ] Users can have more than one pie in their portfolio, allow for diversified portfolios
- [ ] Historical charts load real price data and render within 5 seconds for up to 10 instruments
- [ ] Dividend forecast updates instantly when shares inputs change
- [ ] The app works entirely client-side with no login or API key
- [ ] All inputs validate and show clear error states
- [ ] The app is deployable with `vite build` and serves correctly from a subfolder path