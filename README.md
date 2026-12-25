# Simulating order execution across three venues

**What does it cost to spread a buy order over six hours?** This Python backtest divides an order into 60 equal pieces, simulates each purchase at the ask and compares the average fill with a volume-weighted market benchmark. The notebook keeps one complete BTC and ETH run, including the charts.

[Explore the notebook](Work_Trial_Task_Namit_Shrivastava.ipynb) · [Read the simulator](work_trial_task_namit_shrivastava.py) · [Review the recorded run](Python%20Code%20Logic%20Report_Namit%20Shrivastava.pdf)

## Follow one order

At 09:30 the simulation starts with one unit to buy. `TWAPStrategy` spreads 60 orders of 1/60 unit across the window, including both endpoints. The order schedule answers *when* to trade. The simulator's choice of market row determines *where* each trade fills.

```mermaid
flowchart TD
    M["BTC and ETH · three simulated venues"] --> Q["One-minute quotes and volumes"]
    T["One unit per asset · six hours"] --> O["60 equal TWAP slices"]
    Q --> F["Fill at the last eligible row's ask"]
    O --> F
    F --> P["Quantity-weighted fill price"]
    Q --> V["Market VWAP across venues"]
    P --> C["Difference in basis points"]
    V --> C
```

1. **Build the market.** `MarketDataGenerator` creates an independent price path for each asset and venue. Bids sit five basis points below the simulated price and asks five above it. Volume varies with time of day.
2. **Simulate fills.** For each slice, `ExecutionSimulator` filters by asset and time, then takes `.iloc[-1]`. Because the generator appends rows in venue blocks, the default run selects `VENUE_2`. A best-ask router would need to compare the eligible quotes across venues.
3. **Measure cost.** `PerformanceAnalyzer` weights fill prices by executed quantity and simulated market prices by volume. It also returns the total quantity and gross cost.

## Reading the result

```text
execution cost (bps) = 10,000 × (average fill price − market VWAP) / market VWAP
```

| Asset | Average buy price | Market VWAP | Cost in basis points |
|---|---:|---:|---:|
| BTC | $35,182.78 | $39,393.36 | −1,068.9 |
| ETH | $1,675.01 | $1,884.66 | −1,112.4 |

A negative value means the simulated buyer paid less than the pooled benchmark in that run. Independent venue paths can drift far apart, so the difference combines timing with venue selection. A useful control would compare the same fills against a VWAP calculated only on `VENUE_2`.

## Run locally

From the project directory with Python 3 and a plotting backend available, run the script below. It generates its own data and needs no exchange account or API keys.

```sh
python -m pip install numpy pandas matplotlib
python work_trial_task_namit_shrivastava.py
```

The script prints metrics and opens one figure per asset. Close each window to continue. Prices change between runs because the generator is unseeded. The market line uses a row index while the fills use timestamps, so use the printed values for numerical comparisons.

The [design brief](Work%20Trial%20Task_Namit%20Shrivastava.pdf) explores broader routing decisions. This prototype assumes full fills, omits market impact and leaves the configured commission rate out of the calculation.

*Work-trial project by Namit Shrivastava.*
