# Economy

Reading the market: what to hold, what's moving, how the league's economy is inflating, where the volume is, what to flip and what uniques are worth. Market data only — no login needed (alerts work best with the app open).

Sub-tabs: [Hold](#hold) · [Inflation](#inflation) · [Top movers](#top-movers) · [Market](#market) · [Spreads](#spreads) · [Uniques](#uniques)

The **time window** in the top bar (24h / 3d / 7d / 14d) applies to every sub-tab.

---

## Hold

*Where to park currency so it keeps (or gains) value.*

> Hold needs a few days of price history for the league. On Standard it can stay empty — pick the current trade league.

A leaderboard ranked by **Hold score**: kept value, steadiness, a steady climb and price. On this page the time window means *how long you plan to hold* — the ranking, the return column and the forecast are all for that period.

| Column | Meaning |
|---|---|
| Hold score | The ranking: higher = better place to park value |
| Since start | Change since the league's prices settled |
| Worst drop | Biggest fall since then — how painful a dip was |
| Liquidity | Median daily traded value — can you sell it back? |
| Confidence | Data depth × liquidity (0–100). Low = thin, treat with caution |

- **Category** narrows the list (Currency, Omens, Essences…).
- **Caution** slider: how much a steady price matters to you. At 0 a dip doesn't count; turned up, something that never dipped beats something that dipped and recovered.

**Example:** you made 30 Divines and won't play for a week. Set the window to **7d**, Caution to the middle. The top rows are what has held or grown over a week in past leagues with enough liquidity to sell back.

## Inflation

*How fast prices are moving, across leagues.*

![Inflation](images/economy-inflation.png)

- **Inflation** — prices now vs. the league start (start = 100), per currency. Tick a currency to show its line.
- **Across leagues** — the same curve for past leagues, aligned by league day, so you can see "where we are" compared with them.
- **Economy size** — total traded value per day measured in Mirrors.
- **Anchor** — the currency the chart is measured against (default Divine Orb).

**Use it for:** knowing whether your Exalted are losing value against Divines — if so, convert savings earlier.

## Top movers

*Biggest upward swings across every currency over the window.* Click a row to open the same chart detail the Board uses.

> Fills once the league has enough history for the chosen window.

**Use it for:** spotting something pumping before it hits trade chat.

## Market

*Where the volume is.*

![Market](images/economy-market.png)

- **Busiest markets, last 24h** — the pairs with the most traded value.
- **All markets** — every pair, filterable.
- **Pair history** — pick a pair to chart its rate and volume over time.

---

## Spreads

*Flipping: buy at the low end of a market, list at the high end.*

![Spreads](images/economy-spreads.png)

For every pair the app looks at what **actually traded** each hour (not what's listed — listings are full of bait offers) and takes the cheap end and the dear end:

| Column | Meaning |
|---|---|
| ☆ | Watch this pair (see below) |
| Pair | e.g. Mirror of Kalandra **in** Divine Orb |
| Buy ≈ | What it has traded for at the cheap end (25th percentile, weighted by volume) |
| Sell ≈ | At the dear end (75th percentile) |
| **Spread** | The gap between them, % |
| Traded / day | Value traded per day — can you actually fill orders? |
| Hours | How many hours this market traded in the window (hidden on narrow windows) |
| Price | [Price badge](Board#price-badges): stable / volatile / few trades |
| **Enter** | Whole amounts to type into the exchange for the buy side and the sell side |

- **hide few-trade markets** (on by default) hides markets without enough trades to trust.
- **Filter by currency** narrows the table. Click a column header to sort.
- 24h / 3d / 7d on the right: how far back the spread is measured.

> Gold fees are not taken off the spread shown here. A 2% spread can be eaten by fees on small orders — favour spreads of 5%+ on busy markets.

### Example: flipping Chaos ↔ Divine

1. Filter by *Divine*. Find **Chaos Orb in Divine Orb**: Buy ≈ 0.0058, Sell ≈ 0.0062, Spread **6.9%**, badge **stable**, plenty traded/day.
2. Look at **Enter → buy**: e.g. *1 Divine → 172 Chaos*. Place that buy order on the exchange.
3. When it fills, place the sell side from **Enter → sell**: e.g. *161 Chaos → 1 Divine*.
4. You keep ~11 Chaos per cycle, minus gold fees.

### Watched pairs and spread alerts

Click **☆** on a row to watch it. The pair moves into **Watched pairs** at the top, with its own **Alert at** threshold (%).

- A background check runs every 10 minutes.
- When the spread opens **past your threshold**, you get one alert (sound / banner / Windows notification, per **Settings → Notifications → Signals**).
- It only alerts again after the spread has closed and reopened — no spam.

**Example:** you watch *Exalted in Divine* with Alert at **5%**. Normally it sits at 2%. After a patch dump it jumps to 7% — the alert fires, you open Spreads and place both sides.

![Watched pairs](images/economy-spreads-watched.png)

---

## Uniques

*Unique item prices from poe2scout.*

> poe2scout only tracks unique prices for the current trade leagues — on Standard this list is empty.

The Currency Exchange has no uniques, so this is the app's only unique price list — most useful in a new league's first hours, before you have your own history.

- Search by name, filter by **category**, click **Refresh** to fetch new prices.
- Prices are in Exalted (poe2scout's base). *Listings poe2scout saw* hints at how reliable the price is; **Few listings — rough price** marks thin ones.
- Prices are cached for an hour. If poe2scout is down you still see the last prices, marked as stale.

**Example:** day one of a league, you drop a unique belt you've never priced. Search it in Uniques: 45 Exalted from 12 listings — list it around there instead of guessing.

---

## New league alert

Every 30 minutes the app checks the trade site's league list. When a **new trade league** appears, you get a banner with a **Switch** button (and a signal notification). Hardcore, SSF and Standard versions don't trigger it.
