# Getting Started

## First launch

1. Start **ExileDesk Trade**. The local market-data service starts with it (a few seconds).
2. Market history begins downloading in the background. The top bar shows how far behind it is — the first sync of a league can take a while; prices fill in as it goes.
3. Pick your league from the **league dropdown** in the top bar. Every tab follows it.

![Top bar](images/topbar.png)

> There is no bundled history: a fresh install builds its market history from the public exchange data. In the first hours of a new league, the app falls back to poe2scout for currency prices and uniques.

## The top bar

| Element | What it does |
|---|---|
| **Logo / app name** | — |
| **Search (Ctrl+K)** | Command palette: jump to any tab, open any currency's card, switch league, run screen actions |
| **Board · Stash · Trading · Economy · Settings** | The main tabs. Stash, Trading and Economy have sub-tabs |
| **League dropdown** | The league every tab shows |
| **24h / 3d / 7d / 14d** | The app-wide time window for changes, charts and rankings |
| **Market status** | Green dot = market data is fresh; hover for details |
| **Connect** | Log in to Path of Exile (needed for trading features) |
| **Divine orb** | Appears when market signals fire ("about to move") — click for the inbox |
| **Vaal orb** | Appears on Trading when live searches ping |
| **⟳** | Refresh the current view and kick the market sync |
| **Version chip** | Current version; click to check for updates |

## Log in to Path of Exile

Trading features — the Workspace, live searches, travel to hideout, your Merchant shop and sales history — need your pathofexile.com session. Market tabs (Board, Economy, Arbitrage) work without it.

1. Click **Connect** in the top bar (or **Settings → Account → Log in with Path of Exile**).
2. A Path of Exile login window opens inside the app. Log in as usual (email or Steam).
3. The window closes by itself; Settings shows **Logged in as &lt;your account&gt;**.

![Login window](images/login-window.png)

**If the login window gets stuck** (Cloudflare check, Steam loop): Settings → Account → **Other ways to connect** → log in on pathofexile.com in your normal browser, press F12 → Application → Cookies → copy the **POESESSID** value and paste it into the app. The session is stored encrypted on your PC.

## Where to go next

- Want to snipe items? → [Trading and Live Search](Trading-and-Live-Search)
- Want to make currency on the exchange? → [Economy → Spreads](Economy#spreads) and [Arbitrage and Convert](Arbitrage-and-Convert)
- Want to know what you're worth? → [Stash](Stash)
