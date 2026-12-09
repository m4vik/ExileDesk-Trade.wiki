# Arbitrage and Convert

**Where:** Stash → **Arbitrage**. Market data only — no login needed.

The Currency Exchange prices every pair separately, so sometimes going around a loop (Chaos → Exalted → Divine → Chaos) gives back more than you put in. Arbitrage finds those loops; Convert finds the cheapest way to turn one currency into another.

Both **already subtract the gold fee** the exchange charges for every order.

![Arbitrage loops](images/arbitrage-loops.png)

## What arbitrage can use

Loops start from what you hold. The top panel lists the holdings arbitrage may trade from (Chaos, Exalted, Divine and other hub currencies you marked on the Stash tab). Nothing there? Click **Add what you hold ›** and enter your currency on [Stash](Stash).

## Best loops

Each row is one loop:

| Column | Meaning |
|---|---|
| **Loop** | The path, e.g. Chaos → Exalted → Divine → Chaos |
| **Needs** | How much you put in at the start (sized to your holdings) |
| **Profit** | What you get back above that, after gold fees |
| **Yield** | Profit per hour per 1k gold spent — how efficient the loop is |
| **Gold** | Gold the loop costs in exchange fees |
| **Takes** | Estimated time to fill, at each market's real trading pace |

The default order blends profit, speed and how busy the markets are. Click a column to sort by it.

### Running a loop: the steps

Click a loop to expand its **trade list** — each step as a sentence you'd say ("Give 64 Chaos, get 19 Exalted"), where it happens and what it costs.

**Enter column — whole numbers.** The exchange only accepts whole amounts. The **Enter** column gives the smallest whole pair within 0.5% of the market rate that never asks more than the market gives. Type those numbers and the order fills at (never worse than) the market rate.

**Example:** the market rate is 3.37 Exalted per Chaos. Typing 10 → 33 rounds against you; the Enter column suggests **27 Chaos → 91 Exalted** (3.370, exact). Use that.

![Loop steps with Enter amounts](images/arbitrage-steps-enter.png)

## Convert

*Cheapest way to turn one currency into another.* Pick what you **have** and what you **want**; Convert shows the best path (sometimes through a third currency beats the direct pair) with the same step list and an **Enter:** line of whole amounts.

**Example:** you have 400 Exalted and want Divines. The direct market gives 0.0189 div/ex, but Exalted → Chaos → Divine gives 2% more after fees. Convert shows both the path and what to type at each step.

![Convert](images/arbitrage-convert.png)

## Filters and the algorithm

Open **Filters** to narrow loops: minimum margin (%, in Exalted, per 1k gold), minimum liquidity and traded volume, maximum gold per loop, maximum fill time, *Exchange steps only* (skip recipe steps).

**Arbitrage algorithm** (collapsed) holds the search knobs: maximum steps per loop, fraction of held capital to commit, minutes per exchange step, volume window and the ranking weights. The **Gold value** slider sets how many gold one Divine is worth to you — this changes how heavily gold fees count.

## Tips and limits

- Prices come from executed trades, hour by hour. A loop with a stale market (*Inactive market, prices apart by…*) is risky — someone may already have taken it.
- Big amounts move thin markets. Check **Takes** and the volume before committing a lot.
- Recipe steps (disenchant/combine) can be turned on in **Settings → Market → Recipes**.
