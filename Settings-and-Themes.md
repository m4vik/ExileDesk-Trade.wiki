# Settings and Themes

Everything saves automatically; there is no Save button. The league lives in the top bar, not here. Rarely used options sit behind **Advanced**.

![Settings](images/settings-overview.png)

## Account

- **Log in with Path of Exile:** signs you in to pathofexile.com in a window of this app. Shows **Logged in as …** when done; **Disconnect** signs out.
- **Other ways to connect:** paste a **POESESSID** cookie if the in-app window gets stuck on Cloudflare or Steam (pathofexile.com in your browser → F12 → Application → Cookies → POESESSID). The session is stored encrypted on your PC.
- **Path of Exile account (OAuth, optional):** a second, official-API login. Not needed for trading; the login above is what the trading features use.

## Notifications

![Notifications](images/settings-notifications.png)

Two families of alerts, each with three channels:

| Family | Fires for |
|---|---|
| **Live pings** | New listings from live searches |
| **Signals** | Market signals (Divine orb), watched-pair spread alerts, new league |

| Channel | What it is |
|---|---|
| Banner | A card inside the app |
| Sound | A tone (pick from 10; **Test ping sound** plays it) |
| OS notification | A Windows notification, even when the app is in the background |

Plus one shared **volume**. Folders in Trading can override the live-ping sound and OS notification per folder: see [Folders](Trading-and-Live-Search#folder-icon-colour-sound-and-notification).

## Trading

- **Travel hotkey:** the global key for [travel to hideout](Trading-and-Live-Search#ctrlg-travel-without-leaving-the-game) (default **Ctrl+G**). Click and press a new combination to change it.
- **Workspace:** **export** your searches and folders to a file, or **import** a file (for example, to move to another PC). EE2 history is not included.
- **ExiledExchange2 history:** *Record copied items* on/off, how many entries to keep (20–1000), for how many days (7–90), **Clear history**.
- **ExiledExchange2 searches:** *Match waystone pack size, rarity and drop chance* makes waystone price checks match what actually sets their price.

## Market

- **Reference currency for values:** the currency net worth and values are shown in (Exalted by default).
- **Gold fees (automatic, from game data):** the exchange's gold fee per order, read from game data. *Extra gold per order* lets you add your own margin; manual overrides exist for unusual cases.
- **Gold value:** how much gold a Divine is worth to you (also on the Arbitrage page). It decides how heavily gold fees count.
- **Recipes (disenchant / combine):** let Arbitrage use recipe steps.
- **Fill missing pairs from hourly market data:** fills gaps in thin markets.
- **Unmapped currencies:** item ids seen in market data that couldn't be matched to a trade id automatically. Link them so their markets join the graph.

## Appearance and themes

![Themes](images/settings-themes.png)

Pick a theme; it changes colours only, never the layout.

| Theme | Look |
|---|---|
| **ExileDesk** (default) | Near-black warm stone like the game's panels; gold only for the main action and the current place |
| Vault | The original blue-slate look |
| Ash | Night-navy stone with ember-orange panels |
| Divinity | The one light theme: parchment and bronze |
| Trial of the Sekhemas | Violet-grey stone with cyan light |
| Vaal | Oxblood stone with brass |
| Azmeri | Night navy with bronze panels |

### Custom themes

1. Under **Custom themes**, click **New from…** and pick a theme to start from.
2. Pick the **eight main colours**: background, panel, text, accent and so on. Every other colour is worked out from them; the app itself is the live preview.
3. Under **Advanced**, pin any single colour by hand.
4. Text that would be hard to read is flagged with its contrast ratio; **Auto-fix** nudges the text colour until it reads.
5. **Export** gives the theme as text (JSON) to back up or share.

## Diagnostics and updates

- **Diagnostics** (Advanced): backend health, database sizes, market sync state and a connectivity test. Nothing leaves your PC.
- **Beta updates:** opt in to pre-release builds.
