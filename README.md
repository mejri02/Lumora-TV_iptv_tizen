# Lumora TV

<p align="center"><a href="https://github.com/sponsors/mejri02"><img src="https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F%20Support%20Lumora%20if%20it%20helped%20you-GitHub%20Sponsors-ea4aaa?style=for-the-badge" alt="Support Lumora if it helped you"></a></p>


**A fast, elegant IPTV player for Samsung Smart TVs (Tizen 5.0+, 2019 and newer).**

> **New in version 5.2.0:** a completely new gold-and-navy interface, and Stalker now works end to end — automatic User-Agent selection, a remembered identity per portal, and stream relay through the phone bridge when a portal refuses direct playback. See the release notes for the full list.

Lumora brings your own Live TV, Movies and Series together in a refined gold-and-navy interface built for the remote: a cinematic Hub with a football hero and live match-results panel, Search by mood, streaming-service hubs matched from your own catalog, family profiles with PIN, a dedicated Kids Quest, and global search across everything you have added.

![Lumora Hub](screenshots/hub.jpg)

> **Player only.** Lumora provides no streams, channels or playlists of its own. You enter your own Xtream Codes, Stalker Portal or M3U account, and Lumora plays what your provider gives you. Only use it with content you have the right to watch.

**Download (current release, v5.2.0):** [Latest release](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest) · **Install:** [Apps2Samsung](https://apps2samsung.com/) · **Phone companion:** LumoraBridge, included in the same release

---

## In motion

![Lumora interface animation](screenshots/animation.gif)

The interface is designed around one-press steps: a persistent sidebar, clear focus, logical arrow movement between the sidebar and every row, and a return to exactly where you were when you come back from a detail screen, the player or a menu.

---

## Highlights

- **Sources → Profiles → Server** — choose a saved source, pick who is watching, and enter that server as that profile. Every server choice passes through the profile screen, so favourites, lists, history and settings always belong to the right person.
- **A cinematic Hub** — a seamless sidebar that fades into the screen, a full-bleed football hero with the live match-results panel on it, **Search by mood** at the top, one row of Streaming Hubs with each service's own logo, rich For You cards, and shortcuts to Recent channels, Top rated, Smart lists and Reminders.
- **Football-first Sports** — live scores, fixtures and results for football only, with **Where to Watch** showing the broadcast channels for your chosen countries, matched against the channels in your own catalog.
- **Streaming Services and Smart Picks** — browse your Movies and Series grouped by streaming platform, plus personalised picks drawn from your catalog and viewing.
- **Kids Quest** — a contained, PIN-protected space for children with age-appropriate channels, movies and cartoons, and a PIN-only exit back to the profiles.
- **Profiles with PIN** — separate favourites, lists, order and watch history for each member of the household, with an optional PIN per profile.
- **Global search** — one search across Live TV, Movies and Series in the current server.
- **Stalker that adapts** — User-Agent presets with automatic selection, a remembered "winner" identity per account, bridge relay through your phone when a portal refuses direct playback, and built-in diagnostics.
- **Dual subtitles and automatic subtitle sync** — show two subtitle tracks at once, and let Lumora align an external subtitle to the dialogue automatically (on by default, can be switched off; manual ± delay stays available).
- **Watch with a friend** — watch the same title in sync with someone else, each from your own account.
- **Phone in your hand** — QR account entry, backup and restore, and TvLink phone remote control through the LumoraBridge companion app.
- **Four languages** — Arabic (full right-to-left layout), English, French and Spanish.

---

## Screenshots

<small>Screenshots show the 5.2.0 interface, captured in an emulator with sample data; your own library, artwork and channels will appear in their place.</small>

### Hub — seamless sidebar, football hero, match results, Streaming Hubs, For You and shortcuts

![Hub](screenshots/hub.jpg)

### Live TV — channel list with preview

![Live TV](screenshots/live.jpg)

### Movies — banner poster grid and details

![Movies](screenshots/movies.jpg)

### Series — banner poster grid and details

![Series](screenshots/series.jpg)

### Sources — the All accounts banner

![Sources](screenshots/sources.jpg)

### Sports — football, live and upcoming

![Sports](screenshots/sports.jpg)

### Streaming Services — platforms from your catalog

![Streaming Services](screenshots/platforms.jpg)

### Profiles — who is watching

![Profiles](screenshots/profiles.jpg)

### Kids Quest — a safe space for children

![Kids Quest](screenshots/kids.jpg)

---

## How it works

1. **Add a source** — your own Xtream Codes, Stalker Portal or M3U account, typed on the TV or sent from your phone by QR code.
2. **Choose the source** from your saved sources.
3. **Pick a profile** on the Who-is-watching screen (enter its PIN if one is set), or enter Kids Quest.
4. **Watch** — you land in that server's Hub, with that profile's favourites, lists and history.

Switching server or profile is always a deliberate, visible step, and Back returns you to where you made the choice.

---

## Features

### Hub and discovery

- **Seamless sidebar navigation** to Hub, Live TV, Movies, Series, Sports, Guide, Favourites, Continue, Kids Quest, Settings and your profile — one uniform piece that fades into the screen, reachable from anywhere, with no reliance on colour keys.
- **Football hero with match results** — the featured match is always football: a live or upcoming match from a major league with its broadcast channel badge, falling back to a notable match from the same week with its date and time when no major match is on today. The live **match-results panel** sits on the hero itself, with full team names.
- **Search by mood** at the top of the Hub — make me laugh, make me cry, thrill, scare, romance, family night, bend my mind, crime — matched in three layers (TMDB genre, mood keywords in four languages, rating/year floors) from your own catalog.
- **Streaming Hubs** in one row — Smart Picks plus each service with its own original logo — and rich **For You** cards: Cinema Tonight, Top 10 Today, New Episodes, Weekly Stats and Surprise Me.
- **Your shortcuts** — Recent channels, **Top rated** by weighted TMDB rating and votes, **Smart lists** that build themselves from your conditions, and Reminders.
- **All accounts** — with two or more sources, one gold banner merges every account into a single library: one card per title with backup copies from the other accounts.
- **Continue Watching, Favourites and My Lists** — resume where you left off, keep favourites, and build your own custom lists per profile. A traceless **Guest** profile sits beside Kids Quest in its own row.
- The whole LUMORA orbit logo, a simple clock, and a consistent gold-and-navy design on every screen.

### Live TV, Movies and Series

- **Live TV, Movies and Series tabs** for every source type: Xtream Codes, Stalker Portal (MAC) and M3U playlists.
- **Live preview** beside the channel list — first OK previews, second OK goes full screen — with favourite and add-to-list actions one press away.
- **Guide (EPG)** — programme guide data comes from your provider (Xtream/Stalker EPG or XMLTV), with now/next information and programme reminders that switch to the channel at the right time.
- **Channel numbers** — type a number to jump straight to a channel; `0` returns to the last channel. Fast zapping with CH ▲ ▼.
- **Movies and Series details** with posters, descriptions, ratings and year from [TMDB](https://www.themoviedb.org/), seasons and episodes with watched and in-progress marks, resume, and auto-next episode.
- **Adaptive playback** — HLS/DASH through AVPlay, Shaka Player and native playback; TS/FLV through AVPlay, mpegts.js and native playback. If one engine cannot play a channel, Lumora tries the others automatically and remembers what worked.
- **Subtitles and audio** — embedded track selection, OpenSubtitles search, subtitle delay and size, automatic audio/subtitle language, **dual subtitles** showing two tracks at once, and **automatic subtitle sync** that aligns an external subtitle to the dialogue (on by default, can be switched off).
- **Watch with a friend** — synchronised playback of the same title with another viewer, each using their own account.
- Sleep timer, configurable skip step, picture size and an in-player quick panel for subtitles, audio and playback options.

### Sports — football only

- **Football only** — live scores, fixtures and results with **Live / Today / Tomorrow / Yesterday** views and league grouping and filtering.
- **Where to Watch** — broadcast information from 365Scores for the countries you choose, matched against the channels in your own catalog so you can jump straight to a channel you actually have.
- **Reminders** that switch to the match at kickoff, favourite teams, and match details with venue and kickoff time in the TV's own timezone.

### Profiles and Kids Quest

- **Family profiles** — each with its own favourites, custom lists, ordering and watch history, an avatar, and an optional **PIN**.
- **Who-is-watching** after every server choice, so the right profile is always active for the server you opened.
- **Kids Quest** — a dedicated children's area entered from the profiles or the sidebar, containing only age-appropriate channels, movies and cartoons matched by genre and rating, in Arabic and the app language. Leaving Kids Quest requires the **PIN**, with a lockout after repeated wrong attempts, and returns to the profiles — never straight into the adult interface.

### Search

- **Global search** across Live TV, Movies and Series in the current server, with an on-screen keyboard and text entry from your phone.

### Stalker portals

- **User-Agent presets** — Automatic, MAG, VLC, Chrome, IPTVSmartersPlayer, ExoPlayer, Lavf, Kodi, TiviMate, Smart STB or a custom value.
- **Automatic winner memory** — in Automatic mode Lumora tries identities until one works for your portal and remembers the winner for that account, so an account that only works with a specific identity keeps working without manual setup.
- **Bridge relay** — when a portal refuses direct playback from the TV, Lumora can relay the stream through the LumoraBridge app on your phone with the correct portal headers, and remembers which accounts need the relay.
- **Diagnostics** — a clear, readable report of handshake, profile and stream results to show exactly where a portal succeeds or refuses.
- Portal API calls go through a small proxy (see [Stalker portals and the Vercel proxy](#stalker-portals-and-the-vercel-proxy)); Xtream and M3U sources never need a proxy or a bridge.

### Phone, QR and backup

- **QR account entry** — scan the code on the TV and send an Xtream, Stalker or M3U account from your phone instead of typing URLs with the remote.
- **TvLink phone remote** — control the TV from your phone through LumoraBridge: D-pad, transport and digit keys, live text typing and quick buttons.
- **Backup and restore** — export and import your sources, profiles and settings by QR code or through the phone app.
- **Send photos as wallpaper** from the phone, and share content to the TV.

### Languages and accessibility

- **Arabic, English, French and Spanish**, with a full right-to-left layout in Arabic and left-to-right in the other languages. The interface speaks one language at a time — the one you choose.
- Clear focus indication, logical arrow movement from every position, and on-screen alternatives for every action, so nothing depends on colour keys that many remotes do not have.
- Settings reachable from anywhere; parental lock and locked categories for adult content.

### Privacy

- **No account data leaves the TV** except through features you enable, such as the Stalker proxy, the phone bridge or crash reporting.
- **Crash reporting asks first** — nothing is sent without your choice, and a sent report contains only the app version, TV model and redacted error lines, never account or stream details.

---

## Requirements

- A Samsung Smart TV running **Tizen 5.0 or newer** (roughly 2019 models and later).
- TV and computer (or phone) on the **same network** for installation and phone features.
- A Samsung account, used once to create the signing certificate.
- The `Lumora-TV.wgt` file from the [Releases page](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest) — or install directly from the Apps2Samsung store, below.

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
   - **Xtream Codes** — server URL, username, password
   - **Stalker portal** — portal URL + MAC address
3. Press **Test connection**, then **Save**. You can also scan the QR code and send the account from your phone instead of typing.
4. Choose the saved source, pick your **profile**, and you are in that server's Hub.
5. Open **Live TV**, **Movies** or **Series** from the sidebar, pick a category and press **OK** to play.

---

## LumoraBridge — the phone companion

**LumoraBridge** is the Android companion app for Lumora TV. It is the TvLink phone remote, the bridge to Stalker portals, and the easiest way to send accounts, photos and backups to the TV. Download it from the [Releases page](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest) alongside the TV app (`LumoraBridge-1.0.4-debug.apk`).

### Link the phone to the TV

1. Install LumoraBridge on your Android phone.
2. Put the phone and the TV on the **same Wi-Fi network or hotspot**.
3. On the TV, open the phone-linking screen and scan the QR code with LumoraBridge (**Scan TV QR**), or add the TV by code. Opening a Stalker source shows the same pairing QR beside the download QR — scan it and the page disappears by itself as Stalker opens.
4. Once linked, the TV learns the phone's bridge address automatically — no IP address to type.

### What it does

- **Remote control** — D-pad, system and transport keys, CH +/−, VOL +/−, digit keys, live text typing, and one-tap quick buttons for Sports, Guide, Movies and Series. A sleep timer is built in.
- **Send accounts from the phone** — enter an Xtream, Stalker or M3U account once in the app and send it to the TV.
- **Bridge for Stalker** — the phone relays Stalker portal calls, and streams that a portal refuses to play directly from the TV, with the correct portal headers.
- **Send photos as wallpaper** — pick a photo on the phone and it becomes the TV background.
- **Backup and restore** — back up the TV's settings to the phone and restore them later.
- **TV online indicator, connection test and match alerts** for your favourite teams.
- **Arabic and English** interface with a dark design.

---

## Remote control

| Key | Action |
| --- | --- |
| **▲ ▼ ◀ ▶** | Navigate — arrows move logically between the sidebar and every row |
| **OK** | Open / Play (press again in the Live list for full screen) |
| **Back ↩** | Go back / return to the previous screen |
| **MENU** | Quick panel |
| **0 – 9** | Jump to a channel number · **0** last channel |
| **CH ▲ ▼** | Zap channels |
| **⏪ ⏯ ⏩** | Seek / pause (movies and series) |

Every action is also available on screen, so Lumora works fully with simple remotes that have no colour or number keys.

---

## Stalker portals and the Vercel proxy

Stalker (MAC) portals need HTTP headers (`Cookie`, `Bearer` token, STB user-agent) that a TV browser cannot send, so Lumora sends the portal API calls through a small proxy. Only the portal API goes through it; video streams play directly from the TV, or through the LumoraBridge phone relay when a portal requires it. Xtream and M3U sources need neither.

**You can host your own proxy for free on Vercel** — no coding, only the web dashboard. The ready-to-deploy proxy lives in its own repo: **[github.com/mejri02/lumora-stalker-proxy](https://github.com/mejri02/lumora-stalker-proxy)**.

1. Open the [`lumora-stalker-proxy`](https://github.com/mejri02/lumora-stalker-proxy) repo and click **Fork** to copy it to your own GitHub account.
2. Open [vercel.com](https://vercel.com/) and sign in with GitHub (free *Hobby* plan).
3. **Add New… → Project** → pick your forked `lumora-stalker-proxy` repo → **Import**.
4. Keep the defaults (Framework **Other**) → **Deploy**.
5. Open `https://YOUR-PROJECT.vercel.app/api` — you should see `{"ok":true,"service":"lumora-stalker-proxy",…}`.
6. In Lumora: **Add source → Stalker portal** → enter the portal URL and MAC → **Advanced → Cookie proxy URL** → enter `https://YOUR-PROJECT.vercel.app/api` → **Test connection → Save**.

**Keep it private (recommended):** in Vercel → *Settings → Environment Variables* add `PROXY_KEY` (a long secret) and use `https://YOUR-PROJECT.vercel.app/api?key=SECRET` in the app; optionally `ALLOWED_HOSTS` to lock it to your portal. Portal blocked in your country? Change the **Function Region** in Vercel → *Settings → Functions*.

Full guide and options: see the [proxy repo's README](https://github.com/mejri02/lumora-stalker-proxy#readme).

---

## Credits

- **Sports interface** — adapted from the [APL TV](https://github.com/Knikt/APL-TV) app, with changes made to suit Lumora. Full attribution and licence in `THIRD-PARTY-NOTICES.md`.
- **Match data** — 365Scores, SportScore and ESPN.
- **Playback** — [Shaka Player](https://github.com/shaka-project/shaka-player) (Apache 2.0) and mpegts.js.
- **Metadata** — [TMDB](https://www.themoviedb.org/) for posters, descriptions and ratings. This product uses the TMDB API but is not endorsed or certified by TMDB.

---

## License

Copyright (C) 2026 Saddem Mejri. Released under the [GNU General Public License v3.0](https://github.com/mejri02/Lumora-TV_iptv_tizen/blob/main/LICENSE).

---

## Community

- Telegram: [t.me/AirDropXDevs](https://t.me/AirDropXDevs)
- GitHub: [mejri02](https://github.com/mejri02)

---

Made with ❤️ for the big screen.
