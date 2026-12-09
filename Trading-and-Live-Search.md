# Trading and Live Search

**Where:** the **Trading** tab, with sub-tabs **Workspace**, **Live**, **Regex** and **Mods**.
**Needs:** the desktop app logged in to Path of Exile ([how](Getting-Started#log-in-to-path-of-exile)) for Workspace and Live. Regex and Mods work offline.

---

## Workspace: your saved trade searches

![Workspace](images/trading-workspace.png)

The left rail is a **tree of saved searches and folders**. The right side is the **real trade site**, embedded in the app.

### Save a search

1. Press **+** (or **Ctrl+N**). A new entry appears and the trade site opens.
2. Build the search on the site as usual and press **Search**.
3. The search is **captured automatically**, no copying links. Rename it (double-click, or right-click → Rename).

Click an entry later to reopen exactly that search.

### Add from clipboard (Ctrl+Shift+V)

Copy any of these and press **Ctrl+Shift+V** (or right-click a folder → *Add from clipboard here*):

- a trade site link (`pathofexile.com/trade2/search/...`)
- an exchange link
- **an item copied in game** (Ctrl+C on the item): the app builds a search for that item

### Organise

- **Folders:** **Ctrl+Shift+N** makes a new folder. Drag searches and folders to reorder or nest them.
- Right-click a search: Open, Open in window, Rename, Duplicate, Copy link, Move to, Delete.
- Right-click a folder: also Sort A–Z, **Go live: all searches**, **Stop all live searches**, and the folder's look and alerts (below).
- Type in the rail's filter box to find a search by name or item.

### Find cheapest and Close enough

- **Find cheapest:** the trade site sorts "cheapest first" by its own conversion rates, which can disagree with the market. If the first listing isn't really the cheapest at market rates, the app offers to re-run the search priced in the cheapest currency.
- **Close enough** (broaden): for rares with too few results, loosens the search to similar items step by step.

### ExiledExchange2 history

If you use **Exiled Exchange 2** for price checks, turn on **Settings → Trading → Record copied items**. Every item you price-check in game lands in an *EE2 history* folder as a ready search. *Re-run from item* rebuilds it. For waystones the search also matches pack size, rarity and drop chance.

**Example:** you price-check a rare ring with EE2 in game. Alt-tab: it's already in EE2 history. Click it and the real trade search opens; **Find cheapest** shows it's cheaper priced in Divines.

---

## Folders: one click to go live

![Folder chips](images/trading-folders.png)

*Above: the **Snipes** folder is live (`● 2/2`), so its parent **Maps** shows `● 2/4`. **Muted test** has the muted-speaker icon.*

Every folder shows a **live chip**. `● 3/7` means 3 of the 7 searches inside it (subfolders included) are live.

- **Click the chip:** the whole folder goes live.
- **Click again:** the whole folder stops. If anything inside is live, a click stops it all.

### The 20-search limit

The trade site allows **20 live searches** at once. If a folder doesn't fit, as many as fit go live and a message offers **Replace N others**: it stops that many live searches *outside* the folder and starts the rest of this one.

**Example:** you have *Leveling uniques* (8 searches) live and want *Endgame snipes* (15) instead. Click Endgame's chip: 12 go live and the message says *Replace 3 others*. Click it. Or click Leveling's chip first to stop it, then Endgame's.

### Folder icon, colour, sound and notification

Right-click a folder:

| Menu | Options |
|---|---|
| **Icon** | Default, 12 drawn icons, or currency icons |
| **Color** | Default or a colour tag |
| **Ping sound** | Inherit, **Mute**, or one of 17 tones (plays a preview when picked) |
| **OS notification** | Inherit, On, Off |

**Inheritance:** a search uses the sound and notification of its nearest folder that sets one. A subfolder without its own icon or colour uses its parent's. Set the sound once on a top folder and everything inside follows. Muted folders show a muted-speaker icon.

**Example:** *Mirror-tier snipes* gets a loud *Bell chime* and Windows notification On. *Cheap leveling* gets Mute. You hear only what matters.

![Folder right-click menu](images/trading-folder-menu.png)

---

## Live: the live-search cockpit

![Live tab with pings](images/trading-live-pings.png)

- The list of searches, each with a **Go live** toggle, and the same folder chips.
- **N/20 live:** how many are running.
- **Stop all:** stops every live search.
- **N queued:** pings waiting for the trade site's rate limit (see below).

### Pings

When a live search finds a new listing:

1. The **sound plays immediately**, before the listing details even load.
2. A **ping card** appears at the top: the item's picture, price, seller and their status (online / AFK / offline), and the *folder · search* it came from.
3. A banner follows, plus a Windows notification if that's on for the folder.
4. The **Vaal orb** in the top bar glows: hot while the ping is fresh and the seller is online, cooling as its travel token nears expiry (about 5 minutes), shattered when the item is sold.

### Travel to hideout

The newest ping's big button is **Travel to hideout**. One click sends the trade request and the game moves you to the seller's hideout.

| Button says | Meaning |
|---|---|
| Travel to hideout | Ready, click it |
| Travelling… / Sent ✓ | Request sent |
| Travel (stale) | The token is old and may fail |
| Expired | Token expired; wait for the next ping |
| Sold / gone | Someone was faster |
| Rate-limited | The trade site asked you to wait |

### Ctrl+G: travel without leaving the game

Press **Ctrl+G** anywhere, including **in game**. The app travels to the seller of the **newest usable ping** (token not expired, seller not offline) **without bringing its window up**, so you stay in the game. If there's nothing to travel to, you get a short message, plus a Windows notification if that's on.

Change the key in **Settings → Trading → Travel hotkey**.

**Example:** you're mapping with a *Divine-tier boots* folder live. *Ding.* You press **Ctrl+G** mid-map, portal out, and you're in the seller's hideout.

### Reliability (works on its own)

- **Ping queue:** if the trade site's rate limit is hit, pings are queued (newest first) and fetched as soon as it allows, so none are lost. Pings older than 2 minutes are dropped; stopping a search drops its queued pings.
- **Dead connections:** each live search is checked every 30 seconds; one that's been silent for over 75 seconds is reconnected.
- **After sleep:** waking the PC reconnects every live search at once.

---

## Regex: in-game search strings

![Regex](images/trading-regex.png)

Build the regex you paste into the game's stash or vendor search box.

- **Waystones:** tier range, rarity, corrupted / uncorrupted / delirious, revives, minimum item rarity, drop chance, monster effect, monster rarity and pack size, modifiers you **want** (any or all) and modifiers to **avoid**.
- **Tablets:** tablet type (Irradiated, Ritual, Delirium, Breach, Abyss, Temple, Overseer, Expedition), rarity, minimum uses left, wanted modifiers.
- **Copy regex** puts it on the clipboard; paste it into the in-game search. The game's box takes 250 characters; the app keeps the string under that.

Everything is computed locally. Numbers like "at least 25%" are spelled into exact digit patterns the game understands.

**Example:** you want waystones with *at least 30% pack size* and **no** *monsters reflect*. Tick both, copy, paste into your stash search: only the good maps light up.

## Mods: what can roll

> The modifier tables ship with a market data update; until then the tab says so instead of showing the pool.

Pick an **item type** and item level, or **Paste item** you copied in game. You see every modifier that can roll, its tiers, and how likely each family is: the base pool on top, then what other currencies, essences, alloys and socketables open.

**Use it for:** deciding whether an Exalt slam on your base is worth it, or which essence forces the mod you need.
