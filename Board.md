# Board

The Board is the home screen: one card per currency you care about, priced from what actually traded on the Currency Exchange.

![Board](images/board-overview.png)

## Hubs strip

The row at the top shows the **hubs** — the market's most-traded currencies (Divine, Exalted, Chaos and similar). Most trades route through them, so they are the easiest to buy and sell. Each chip shows the current rate; click one to open its card.

## Price cards

Each card shows:

| Part | Meaning |
|---|---|
| Big number | Current price, in the currency picked under **priced in** |
| Green/red % | Change over the window chosen in the top bar (24h / 3d / 7d / 14d) |
| Line | Price over that window |
| traded … ago | When this market last traded |
| **Price badge** | How much to trust the price (below) |
| priced in | Switch the currency this card is priced in (defaults to its busiest market) |

### Price badges

| Badge | Means | What to do |
|---|---|---|
| **stable** | Many traded hours and the price barely moves between them | Safe to act on |
| **volatile** | Trades often, but the price swings a lot hour to hour | Use limit orders, expect slippage |
| **few trades** | Too few traded hours to trust, or the price comes from poe2scout / through other currencies | Check the exchange yourself before trading |

## Add and remove cards

- **Add:** type in the add box (or Ctrl+K → *Add a currency*) and pick a currency.
- **Remove:** hover a card → ✕.

## Card details and forecast

Click a card to open its detail view: a bigger chart, how fresh the price is, and its value in every other major currency.

When there is enough history, the detail also shows the **league arc**: the price so far this league ("you are here, day N"), a projected band for the coming days based on similar past leagues, and buy/sell window hints.

![Card detail with league arc](images/board-card-detail.png)

## Market signals (Divine orb)

When the background analysis spots a currency that looks about to move, a golden **Divine orb** appears in the top bar. Click it for the list of signals; each one opens the same card detail. Turn the sound and pop-ups for signals on or off in **Settings → Notifications**.

## Example

*You farmed 40 Omens of Whittling and want to know whether to sell now.* Add Omen of Whittling to the Board, set the window to **7d**. The card says **+31%**, badge **volatile**. Open the card: the league arc shows the price usually peaks a few days later in past leagues — but a volatile badge means list in parts rather than dumping all 40 at once.
