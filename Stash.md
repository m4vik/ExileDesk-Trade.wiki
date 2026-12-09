# Stash

The Stash tab is about **what you own and what to do with it**. It has four sub-tabs: **Stash**, **Merchant**, **Arbitrage** and **Strat Calculator**.

## Stash — holdings and net worth

![Stash tab](images/stash-holdings.png)

Enter what you hold (currency and items) and the app values it at live exchange rates.

- **Net worth** — everything you listed, valued in your reference currency.
- **Liquid net worth** — only what you marked as liquid (easy to sell right now). Untick an item's *Count toward liquid net worth* box for things you're not selling.
- Items are grouped like the game's Currency Exchange categories (Currency, Ritual, Breach, Essences…), with each item's share of your net worth.
- The **Arbitrage can trade from this** mark tells [Arbitrage](Arbitrage-and-Convert) which holdings a loop may start from.

**How to add holdings:** type in *Add currency or item…*, pick it, type the amount. Use *Find in stash* to filter a long list.

### Your sales history

Beside your holdings is the trade site's **Merchant History** — what sold from your shop. New sales are credited to your holdings automatically. Click the fetch button to pull the latest; the panel shows sales for the last 24 h and 7 d. (The trade site limits how often this can be fetched, so the app never re-fetches on its own when you switch tabs.)

*Needs:* logged in to Path of Exile.

## Merchant — review Ange's shop

![Merchant review](images/stash-merchant.png)

Loads your active Instant Buyout listings and gives every one a verdict:

| Verdict | When | Action |
|---|---|---|
| **Reprice** | The currency you priced it in lost 15%+ of its value since you listed it | Re-list at today's value |
| **Cut price** | Listed 3+ days and not sold | Lower the price (the *Cut steps* column suggests a waterfall of cuts) |
| **Vendor / Disenchant** | Stale **and** worth about 2 Chaos or less | Take it out and vendor/disenchant to free a slot |
| fresh | Recently listed, price still fair | Nothing |

Use the filter pills (*Needs action*, *Reprice*, *Cut price*, *Vendor*) to work through one kind at a time. For each filter the app builds an **in-game highlight regex** so you can paste it into the shop search and see exactly those items. Rare items need mod matching — *Open in Workspace* runs a real trade search for them; the *Market floor* column shows the cheapest comparable listing.

**Example:** you come back after a weekend. Merchant shows *12 need action*: 3 reprice (you listed in Exalted and Exalted fell), 6 cut, 3 vendor. Click **Vendor**, copy the regex, paste it in Ange's shop search, pull the 3 highlighted items out.

## Arbitrage

Profit loops and conversions on the Currency Exchange. See [Arbitrage and Convert](Arbitrage-and-Convert).

## Strat Calculator — profit per hour of a farming strategy

![Strat Calculator](images/stash-strat-calc.png)

Track a farming strategy as a session and see what it earns in **Divines per hour**.

1. **New strat** — name it (e.g. *Breach T15 juiced*). Strats live in a folder tree on the left (drag to reorder, import/export as a file).
2. Enter costs **in each map** (waystone, tablets, scarabs…) and the loot you get. Prices fill in from the market; *Refresh its prices* updates them.
3. Start the **timer** and play. Press **+1** for each map (right-click takes one back).
4. **Profit / hour** updates as you go.

**Auto-timer:** the app reads the game's `Client.txt` log. It pauses the timer in hideout/town and when you go AFK, resumes when you enter a map, and counts each new map instance once — re-entering the same map through a portal doesn't double-count.

Number boxes accept what you type naturally: `1,5`, `3*12`, `40k`. ↑/↓ step by one, Shift by ten.

**Example:** compare two strats — *Breach* earns 4.1 div/h, *Ritual* 3.2 div/h after tablet costs. Run Breach.
