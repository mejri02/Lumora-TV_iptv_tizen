# Lumora TV

**A fast IPTV player for Samsung Smart TVs (Tizen 5.0+, 2019 and newer) — version 5.1.8.**

![Lumora Home — Football theme](screenshots/hub-football.jpg)

> **Player only.** Lumora provides no streams, channels or playlists of its own. You enter your own Xtream Codes, Stalker Portal or M3U account and it plays what your provider gives you.

---

## Launch animation

![Lumora launch animation](screenshots/splash.gif)

On launch, the Lumora mark breathes with a soft glow while the `LUMORA` wordmark fades in — a short CSS animation (`breathe`, `markGlow`, `wordIn`) that plays before the Home screen appears. It can be switched off in **Settings → Performance → Animations**.

## In-app animation

With **Animations** enabled (**Settings → Performance → Animations**), the interface moves with the remote: focus glides across the Home tiles, lists follow the cursor as it moves, screens fade into each other, and match rows glide under the cursor.

![Home — focus glides across tiles](screenshots/anim-hub-focus.gif)

![Home to Live TV — screen transition](screenshots/anim-transition.gif)

![Browse — focus moves down the channel list](screenshots/anim-browse.gif)

![Matches — focus glides across match rows](screenshots/anim-matches.gif)

---

## ✨ Highlights

- **Shaka Player** — HLS and DASH play through `AVPlay → Shaka → native`. TS/FLV use AVPlay → mpegts.js → native.
- **Matches** — live scores and fixtures powered by 365Scores, with a **Tomorrow** tab, reminders that auto-zap to the match, and **Where to Watch** (exact 365Scores broadcast channels matched to your provider's channels). Match times follow the TV's own clock.
- **No-posters mode** — text-only lists for slower TVs or metered connections (Settings → Performance).
- **Watched & in-progress marks** — watched movies/episodes get a green ✓, unfinished ones show `▶ time (%)` with a progress bar, and each series header shows `✓ x/y`.
- **Performance section** — Light mode, animations, prebuffer next channel, background library refresh.
- **Hide / Move** — 🟢 Green hides an item (with restore), ⏸ Pause reorders the focused category or item.
- **Section tabs + Go to menu** — Live TV / Movies / Series tabs, and a Go to menu (STOP key) for quick jumps.
- **Crash reporting with consent** — if the app crashes, it asks before sending a redacted report as a GitHub issue.
- **15 themes**, including the plain **Minimal** theme, with **Football as the first-install default**. All theme images are AI-generated.
- **TV-local match times** — kickoffs are shown in the TV's own timezone.

---

## Screenshots

All screenshots below are real captures of the app running on the TV engine (Chromium 63).

### Matches — live scores, Tomorrow tab, Where to Watch

![Matches screen](screenshots/matches.jpg)

### Movies — TMDB posters, ratings, details

![Movies grid](screenshots/movies.jpg)

### Series — episode stills, watched count

![Series seasons screen](screenshots/series.jpg)

---

## Features

### Watching

- **Live TV, Movies and Series** from Xtream Codes, Stalker Portal (MAC) or M3U playlists.
- **Adaptive playback** — HLS/DASH: AVPlay → Shaka → native; TS/FLV: AVPlay → mpegts.js → native. Automatic format detection — streams always play in Auto format.
- **Fast zapping** and **prebuffer next channel** for near-instant channel changes.
- **Live preview** in the channel list (Quick panel), **mini player** when browsing.
- **Channel numbers** — type a number to jump straight to a channel; `0` returns to the last channel.
- **Sleep timer** — 15 / 30 / 60 / 90 / 120 minutes.
- **Subtitles** — OpenSubtitles search, subtitle URL, per-source delay, size setting, automatic audio/subtitle language.
- **Resume** movies and episodes where you left off, **auto-next episode**, configurable skip step (3 / 5 / 10 / 20 / 30 s).

### Library

- **Favorites**, **Continue Watching** and **Recently watched** on the Home screen.
- **Watched ✓ / in-progress ▶** marks everywhere, with a per-series `✓ x/y` count.
- **Hide** items you don't want (restorable) and **Move** categories or items into your own order.
- **Search** within each section, **sort** options, **clean channel names**, adult filter.
- **TMDB posters, descriptions, ratings and year** for movies and series (optional API key in Settings → Library).
- **Backup / restore** via QR code, and **reopen last channel** on launch (optional).

### Matches

- Live scores, today's fixtures and **tomorrow's fixtures** (Tomorrow tab, fetched on demand).
- **Reminders** — set one on a match and the app zaps to it automatically at kickoff.
- **Where to Watch** — shows the exact channels broadcasting the match (from 365Scores), matched against your provider's channels. If 365Scores names no channel, it stays empty — nothing is guessed.
- **My Teams / favourite teams**, leagues filter, calendar view.
- Match detail with a venue photo behind the scoreboard.
- Times are shown in the **TV's own timezone**.

> **Credit:** the Matches interface is adapted from the [APL TV](https://github.com/Knikt/APL-TV) app, with changes made to suit Lumora (see `THIRD-PARTY-NOTICES.md` for the full attribution and licence).

### Guide (EPG)

- Up to **7 days** of programme data (Settings → Guide → EPG days: 1 / 2 / 3 / 5 / 7; default 3).
- Guide data comes **only from your provider** (Xtream/Stalker short EPG or XMLTV) — no public EPG sources.
- Now/next bars in the channel list, programme reminders with auto-zap.

### Personalisation

- **15 themes** — Web Guard, Sakura, Night Guard, Golden Warrior, Football, Sunny Birds, Warriors Trio, Neon Mask, City Skyline, Shadow Hunter, Shadow Legion, Cosmic Ring, Neon City, Cursed Flames and Minimal. The whole interface (browser and player) follows the theme's colours.
- **Football is the first-install default**; Minimal is a plain, picture-free theme for a calmer look.
- **All theme images are AI-generated.**
- **Custom wallpapers** — send any photo from your phone via the Connect page (QR code on the TV) and it becomes the app background.
- **4 languages** — English, العربية, Français, Español.
- **Light mode** and **No-posters mode** for older or slower TVs.

### Safety & privacy

- **Parental lock / PIN** and locked categories.
- **Crash reporting asks first** — a report is only sent if you choose *Send once* or *Always send*; it contains only the app version, TV model and redacted error lines (no account or stream details). Reports are filed as GitHub issues.
- **No account data leaves the TV** except through the features you enable (Stalker proxy, crash reports, Trakt).

---

## 🎨 Themes

| Football (default) | Minimal | Sakura | Night Guard |
|---|---|---|---|
| ![Football theme](screenshots/hub-football.jpg) | ![Minimal theme](screenshots/hub-minimal.jpg) | ![Sakura theme](screenshots/hub-sakura.jpg) | ![Night Guard theme](screenshots/hub-nightguard.jpg) |
| Golden Warrior | Warriors Trio | City Skyline | Cosmic Ring |
| ![Golden Warrior theme](screenshots/hub-golden-warrior.jpg) | ![Warriors Trio theme](screenshots/hub-warriors-trio.jpg) | ![City Skyline theme](screenshots/hub-skyline.jpg) | ![Cosmic Ring theme](screenshots/hub-cosmic-ring.jpg) |

All 15 themes: Web Guard, Sakura, Night Guard, Golden Warrior, **Football** (default), Sunny Birds, Warriors Trio, Neon Mask, City Skyline, Shadow Hunter, Shadow Legion, Cosmic Ring, Neon City, Cursed Flames, **Minimal**. All theme images are AI-generated.

---

## Requirements

- A Samsung Smart TV running **Tizen 5.0 or newer** (roughly 2019 models and later).
- TV and computer (or phone) on the **same network**.
- A Samsung account (used once to create the signing certificate).
- The `Lumora-TV.wgt` file — from the [Releases page](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest).

---

## Install on your TV with Apps2Samsung

[**Apps2Samsung**](https://apps2samsung.com/) is a free, open-source side-loader for Samsung Tizen TVs. It runs on Windows, macOS, Linux and Android.

> **Lumora is listed directly in the Apps2Samsung store** — open Apps2Samsung, find **Lumora** in the store, and tap Install. That is the easiest way to get it. The manual steps below are only for installing a specific `.wgt` file yourself. (Catalog entry: [`Apps2Samsung/tizen-community-packages`](https://github.com/Apps2Samsung/tizen-community-packages), package `mejri02__Lumora-TV_iptv_tizen.json` — the store tracks the last published release.)

### 1. Enable Developer Mode on the TV

1. Open the **Apps** panel on the TV.
2. Using the remote's number pad, type **`1 2 3 4 5`**.
3. Switch **Developer mode** to **On**.
4. In the **Host PC IP** field, enter the **IP address of the computer (or phone) you will install from**.
5. Confirm, then **restart the TV** (hold the power button until it turns off, then turn it back on).

> To find your computer's IP: Windows `ipconfig`, macOS/Linux `ifconfig` or `ip a` — use the local address, usually `192.168.x.x`.

### 2. Install with Apps2Samsung

1. Download `Lumora-TV.wgt` from the [Releases page](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest). Then download and open Apps2Samsung from [apps2samsung.com](https://apps2samsung.com/).
2. Make sure the computer is on the **same Wi-Fi / LAN** as the TV.
3. **Scan** the network and select your TV, or enter the TV's IP address manually (TV: *Settings → General → Network → Network Status → IP Settings*).
4. When asked, **sign in with your Samsung account**. This creates the signing certificate once; it is reused for later installs on that TV.
5. Choose the **Custom WGT / TPK** option and select **`Lumora-TV.wgt`**.
6. Click **Install** and wait for the success message.
7. On the TV, open **Apps** and launch **Lumora**.

---

## Quick start

1. Launch **Lumora** on the TV.
2. Choose **Add source** and pick a type:
   - **M3U Playlist** — name + playlist URL
   - **Xtream Codes** — server URL, username, password (stream format is always **Auto**)
   - **Stalker portal** — portal URL + MAC address
3. Press **Test connection**, then **Save**.
4. Open the source → **Live TV**, pick a category and press **OK** to play.

Enter URLs from your phone instead — use **Link phone** (Home screen) or the **Phone** button on the Add source form.

---

## LumoraBridge — the phone companion

**LumoraBridge** is the Android companion app for Lumora TV. It turns your phone into the TV's remote, its bridge to Stalker portals and YouTube, and the easiest way to send photos and accounts to the TV. Download it from the [Releases page](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest) alongside the TV app (`LumoraBridge-1.0.0-debug.apk`).

### Link the phone to the TV

1. Install LumoraBridge on your Android phone.
2. Put the phone and the TV on the **same Wi-Fi network or hotspot**.
3. On the TV, open **Link phone** (Home screen) and scan the QR code with LumoraBridge (**Scan TV QR**), or add the TV by code. One QR code pairs the phone — the pairing secret itself never travels over the network; only signed messages do.
4. Once linked, the TV learns the phone's bridge address automatically — no IP address to type.

### What it does

- **Remote control** — D-pad, system and transport keys, colour keys, CH +/−, VOL +/−, digit keys, live text typing, and one-tap quick buttons for Sports, Guide, Movies and Series. A sleep timer is built in.
- **TV online indicator** — see at a glance whether the TV is connected.
- **Send photos as wallpaper** — pick a photo on the phone and it becomes the TV background (compressed automatically, 1 MB limit).
- **Send accounts from the phone** — enter an Xtream, Stalker or M3U account once in the app and send it to the TV. Passwords and MAC addresses are typed fresh and are never stored on the phone.
- **Bridge for Stalker and YouTube** — the phone relays Stalker portal calls and YouTube for the TV, so portals that need special headers work from the TV, and YouTube videos shared from the phone play on the TV.
- **Backup and restore** — back up the TV's settings to the phone and restore them later.
- **Connection test** — checks the bridge server, the TV link and the Stalker proxy in one tap.
- **Match alerts** — get notified when one of your favourite teams kicks off.
- **Arabic and English** interface, dark theme, with hotspot auto-start and a bridge watchdog keeping the connection up.

---

## Remote control

| Key | Action |
|---|---|
| **▲ ▼ ◀ ▶** | Navigate |
| **OK** | Open / Play (press again in the list for full screen) |
| **Back ↩** | Go back / Exit |
| 🟢 **Green** | Hide item (browse) |
| 🟡 **Yellow** | Favorite (browse) · Sources (Home) |
| 🔵 **Blue** | Search (browse) |
| 🔴 **Red** | Refresh |
| ⏸ **Pause** | Move category / item (browse) |
| **■ Stop** | Go to menu |
| **MENU** | Quick menu · Settings (Home) |
| **INFO** | Lock category |
| **0 – 9** | Jump to a channel number · **0** last channel |
| **CH ▲ ▼** | Zap channels |
| **⏪ ⏯ ⏩** | Seek / pause (movies and series) |

The available keys are always shown in the bar at the bottom of each screen.

---

## Settings

Settings are organised as collapsible sections — open a section to see its rows, BACK closes the section first, then exits.

| Section | Options |
|---|---|
| **Phone** | Pair with code, link a phone |
| **Appearance** | Language, theme, clock, animations |
| **Performance** | Light mode, animations, prebuffer next channel, refresh library in background, No-posters mode |
| **Playback** | Picture size, player engine (Automatic / AVPlay / HTML5-Shaka / MPEG-TS only), buffer mode, fast zapping, resume, auto-next, skip step (3 / 5 / 10 / 20 / 30 s), info-bar duration, reconnect attempts, live preview, sleep timer, subtitle/audio language |
| **Guide** | EPG days (1 / 2 / 3 / 5 / 7), Stalker time zone |
| **Library** | Sort order, clean names, adult filter, open last source, reopen last channel, auto-refresh, cache lifetime, TMDB API key |
| **Trakt** | Client ID, Client Secret, Connect, Sync watched, Disconnect |
| **Security** | Parental lock, locked categories, PIN |
| **Backup** | Export / import backup via QR |
| **Data** | Storage used, clear image cache, clear libraries, favorites, progress, reset, erase all |
| **About** | Version and app info — Developed by Mejri02 |

### TMDB descriptions (optional)

Get a free API key from [themoviedb.org](https://www.themoviedb.org/settings/api) and enter it in **Settings → Library → TMDB API key**.

---

## Stalker portals & the Vercel proxy

Stalker (MAC) portals need HTTP headers (`Cookie`, `Bearer` token, STB user-agent) that a TV browser cannot send, so Lumora sends the portal calls through a small proxy. **You can host your own for free on Vercel** — no coding, only the web dashboard. Only the portal API goes through it; video streams play directly from the TV.

The ready-to-deploy proxy lives in its own repo: **[github.com/mejri02/lumora-stalker-proxy](https://github.com/mejri02/lumora-stalker-proxy)**.

**1. Get the proxy** — open the [`lumora-stalker-proxy`](https://github.com/mejri02/lumora-stalker-proxy) repo and click **Fork** (top right) to copy it to your own GitHub account. Nothing to download or upload — the repo already contains everything Vercel needs (`api/index.js`, `vercel.json`, `package.json`).

**2. Deploy on Vercel**
1. Open [vercel.com](https://vercel.com) and sign in with GitHub (free *Hobby* plan).
2. **Add New… → Project** → pick your forked `lumora-stalker-proxy` repo → **Import**.
3. Keep the defaults (Framework **Other**) → **Deploy**.
4. Open `https://YOUR-PROJECT.vercel.app/api` — you should see `{"ok":true,"service":"lumora-stalker-proxy",…}`.

**3. Add it to Lumora**
1. **Add source → Stalker portal** → enter the portal URL and MAC.
2. Open **Advanced → Cookie proxy URL** and enter `https://YOUR-PROJECT.vercel.app/api`.
3. **Test connection → Save**.

> **From the phone / web interface:** "Link phone" sends only the portal URL and MAC, so the source arrives using the app's default proxy. Once it appears on the TV, edit the source → **Advanced → Cookie proxy URL** and paste your own address. Building the app yourself? Set `STALKER_PROXY` in `js/config.js` to use yours for every source.

**Keep it private (recommended):** in Vercel → *Settings → Environment Variables* add `PROXY_KEY` (a long secret) and use `https://YOUR-PROJECT.vercel.app/api?key=SECRET` in the app; optionally `ALLOWED_HOSTS` to lock it to your portal. Portal blocked in your country? Change the **Function Region** in Vercel → *Settings → Functions*.

Full guide and options: see the [proxy repo's README](https://github.com/mejri02/lumora-stalker-proxy#readme).

---

## Crash reporting

If Lumora crashes, the next launch asks what to do: **Send once**, **Always send**, **View report** or **Do not send**. A sent report contains only the app version, the TV model and the last redacted error lines — no usernames, passwords, stream URLs or account data. It is filed as a GitHub issue in this repo through a small relay. Nothing is sent without your choice.

---

## Project structure

```
Lumora-TV_iptv_tizen/
├── config.xml          Tizen widget manifest (version 5.1.8, Tizen 5.0)
├── index.html          UI markup
├── css/style.css       Themes and layout
├── images/             Tiles, backdrops, theme art (all AI-generated)
├── screenshots/        Screenshots used in this README
├── THIRD-PARTY-NOTICES.md
└── js/
    ├── app/            UI layer
    │   ├── core.js       State, sources, storage keys
    │   ├── browse.js     Lists, posters, loading banner, retry hints, name marquee
    │   ├── playback.js   Pause UI, seek flash, Up next, watched marks, EPG panel
    │   ├── quick.js      Quick menu (subtitles, engine switch)
    │   ├── settings.js   Settings screen (accordion), storage tools
    │   ├── hub.js        Home screen, source switcher
    │   ├── matches.js    Matches screen (list, detail, reminders, calendar)
    │   ├── sports.js     365Scores / ESPN / SportScore data
    │   ├── leagues.js    Leagues picker
    │   ├── reminders.js  Match reminders
    │   ├── wallpaper.js  Custom wallpapers (ntfy / QR)
    │   ├── trakt.js      Trakt.tv
    │   ├── link.js       Phone pairing (QR / code)
    │   └── library.js · favorites.js · input.js · home.js · form.js · modal.js · overlays.js · catalog.js · ui.js · start.js · tvguide.js · vscroller.js · lumora2.js · cast.js · features.js · focus.js · bootload.js · snapshots.js
    ├── player.js       AVPlay / Shaka / mpegts.js engine chain
    ├── playerctl.js    Subtitle delay/size, no-audio fallback
    ├── xtream.js       Xtream Codes client (Auto format, EPG)
    ├── stalker.js      Stalker portal client (uses the proxy)
    ├── m3u.js          M3U parser
    ├── tmdb.js         TMDB metadata
    ├── net.js          Network layer, retries, image cache
    ├── store.js        IndexedDB library cache
    ├── i18n.js         English / Arabic / French / Spanish strings
    ├── settings.js     Persistent settings
    ├── icons.js        Icon set
    ├── lumora.js       Crash reporting, session tracking
    ├── helper.js       Helper service client
    ├── config.js       Version, default proxy, relay
    ├── qr.js           QR code for phone pairing
    └── lib/            shaka-player.compiled.js, mpegts.js, dayjs, fflate, gsap, idb
```

To repackage, zip the contents of the folder (with `config.xml` at the root) and rename the archive to `.wgt`.

---

## Credits

- **Matches interface** — adapted from [APL TV](https://github.com/Knikt/APL-TV) (MIT), with changes made to suit Lumora. Full attribution and licence in `THIRD-PARTY-NOTICES.md`.
- **Match data** — 365Scores, SportScore and ESPN (shown in-app as "Powered by SportScore · ESPN").
- **Playback** — [Shaka Player](https://github.com/shaka-project/shaka-player) (Apache 2.0), mpegts.js.
- **Metadata** — [TMDB](https://www.themoviedb.org/) for posters, descriptions and ratings.
- **Theme images** — all AI-generated.

---

## License

Released under the [MIT License](LICENSE).

---

## Community

- Telegram: [t.me/AirDropXDevs](https://t.me/AirDropXDevs)
- GitHub: [mejri02](https://github.com/mejri02)

---

<div align="center">
Made with ❤️ for the big screen.
</div>
