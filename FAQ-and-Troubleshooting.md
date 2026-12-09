# FAQ and Troubleshooting

## General

**Is it safe? Does it send my data anywhere?**
It runs on your PC. It talks only to pathofexile.com (trade and login, with your own session), poe2scout.com (public prices) and github.com (update checks). No telemetry, logs or reports are sent anywhere.

**Does it automate trades or play the game for me?**
No. Every trade request is triggered by you: a click on *Travel to hideout* or a press of Ctrl+G sends exactly one request. The app never clicks inside the game.

**Windows says "Windows protected your PC".**
The build isn't code-signed. Click **More info → Run anyway**. You only see it once per version.

**I used Arbiter. Do I lose my searches?**
No. On first launch ExileDesk Trade copies your Arbiter profile: searches, folders, settings and holdings. Keep Arbiter closed while ExileDesk Trade runs.

## Market data

**Prices are empty or "waiting for data".**
On a fresh install the app builds its market history from scratch; the top bar shows how many hours behind it is. Give it time on the first run. In the first hours of a new league, prices come from poe2scout and carry a **few trades** badge.

**Why do the Board and the trade site show different prices?**
The app uses what actually **traded**, hour by hour. The trade site shows what's **listed**, including bait offers. They usually agree on busy markets and differ on thin ones; the price badge tells you which case you're in.

**A new league started. What do I do?**
A banner appears with a **Switch** button. Or pick it from the league dropdown in the top bar.

## Trading and live search

**Workspace shows a login page / searches don't capture.**
You're not logged in. Top bar **Connect**, or Settings → Account → Log in with Path of Exile.

**The login window is stuck on Cloudflare or Steam.**
Settings → Account → **Other ways to connect** → paste your POESESSID cookie from your normal browser.

**A folder won't go fully live.**
The trade site allows 20 live searches at once. Use **Replace N others**, or stop another folder first.

**Ctrl+G does nothing.**
- There must be a ping whose travel token hasn't expired (about 5 minutes) and whose seller isn't offline.
- Another program may own Ctrl+G. Settings → Trading → Travel hotkey shows whether the key is active; pick another one if it isn't.

**Pings arrive late or I see "N queued".**
The trade site's rate limit was hit; queued pings are fetched as soon as it allows. Fewer live searches means fewer waits.

**No sound on pings.**
Check Settings → Notifications → Live pings → Sound, the volume, and whether the search's folder is **muted** (muted-speaker icon). Use **Test ping sound**.

**Travel button says "Rate-limited".**
The trade site asked you to slow down. Wait a few seconds; the next ping works as normal.

## Exchange tools

**The Enter amounts look odd (e.g. 27 → 91).**
The exchange accepts whole numbers only. Those are the smallest whole amounts that match the market rate within 0.5% without ever giving you a worse rate. Rounding to "nice" numbers usually costs you.

**Spreads look big but my flip made nothing.**
Spreads don't subtract gold fees, and thin markets don't fill. Prefer **stable** markets with good *Traded / day*, and spreads of 5% or more.

**Arbitrage shows no loops.**
Loops start from what you hold. Add Chaos, Exalted or Divine on Stash and mark them *Arbitrage can trade from this*. Also loosen **Filters**.

## Where is my data?

`%APPDATA%\ExileDesk Trade`. Back up this folder to keep everything. To move searches only, use Settings → Trading → Workspace → export/import.
