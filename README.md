# Lumora TV

<p align="center"><a href="https://github.com/sponsors/mejri02"><img src="https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F%20Support%20Lumora%20if%20it%20helped%20you-GitHub%20Sponsors-ea4aaa?style=for-the-badge" alt="Support Lumora if it helped you"></a></p>


**A fast, elegant IPTV player for Samsung Smart TVs (Tizen 5.0+, 2019 and newer).**

> **New in version 5.2.11:** a lighter, faster Hub with large Live TV, Movies, Series, Sports and Playlist cards and Platforms in the sidebar; Movies and Series load completely once — with progress, percentage and remaining time — then browse from saved disk blocks without reloading on every entry; safer cache saving on internal storage and USB; and Light mode now stays on permanently after a first startup crash on weaker TVs. See the release notes for the full list.

Lumora brings your own Live TV, Movies and Series together in a refined gold-and-navy interface built for the remote: a light Hub with large section cards that opens fast and does no heavy work in the background, Platforms matched from your own catalog, family profiles with PIN, a dedicated Kids Quest, all-sports coverage, and global search across everything you have added.

![Lumora Hub](screenshots/hub.jpg)

> **Player only.** Lumora provides no streams, channels or playlists of its own. You enter your own Xtream Codes, Stalker Portal or M3U account, and Lumora plays what your provider gives you. Only use it with content you have the right to watch.

**Download (current release, v5.2.11):** [Latest release](https://github.com/mejri02/Lumora-TV_iptv_tizen/releases/latest) · **Install:** [Apps2Samsung](https://apps2samsung.com/) · Install over the previous version and keep your data — do not delete the old version or clear its data.

---

## Highlights

- **Sources → Profiles → Server** — choose a saved source, pick who is watching, and enter that server as that profile. Every server choice passes through the profile screen, so favourites, lists, history and settings always belong to the right person.
- **A light, fast Hub** — five large cards (Live TV, Movies, Series, Sports, Playlist) on Lumora's gold-and-navy background, with Guide, Search, Favourites, Continue, Platforms, Kids, Change server, Settings and Profile in the sidebar. Nothing heavy loads behind the Hub: a section loads only when you press it, and the cursor starts on Live TV.
- **All-sports Sports** — live scores, fixtures and results across sports, with **Where to Watch** showing the broadcast channels for your chosen countries, matched against the channels in your own catalog.
- **Platforms** — browse your Movies and Series grouped by streaming platform, matched from your own catalog.
- **Kids Quest** — a contained, PIN-protected space for children with age-appropriate channels, movies and cartoons, and a PIN-only exit back to the profiles.
- **Profiles with PIN** — separate favourites, lists, order and watch history for each member of the household, with an optional PIN per profile.
- **Global search** — one search across Live TV, Movies and Series in the current server.
- **Load once, then browse from disk** — an incomplete Movies or Series section loads completely once, showing progress, percentage, elapsed and approximate remaining time, and opens when complete and saved. Later entries read saved disk blocks in small windows, so even very large catalogs reopen without downloading again and without keeping the whole list in memory.
- **Built for weaker TVs** — cache can live on internal storage (one account) or a USB drive (up to three accounts), saving waits for a USB drive that is still becoming ready instead of failing, and if the app ever crashes during startup, Light mode switches on permanently until you turn it off in Settings.
- **Stalker that adapts** — User-Agent presets with automatic selection, a remembered "winner" identity per account, and a built-in local helper, so no external phone bridge is needed.
- **Dual subtitles and automatic subtitle sync** — show two subtitle tracks at once, and let Lumora align an external subtitle to the dialogue automatically (on by default, can be switched off; manual ± delay stays available).
- **Watch with a friend** — watch the same title in sync with someone else, each from your own account.
- **Phone in your hand** — QR account entry, backup and restore, and TvLink phone remote control through the LumoraBridge companion app.
- **Four languages** — Arabic (full right-to-left layout), English, French and Spanish.

---

## Screenshots

<small>Screenshots of the new Hub in 5.2.11, captured in an emulator with sample data. Your own account status will appear in place of the sample.</small>

### Hub — large section cards, sidebar and hint buttons, cursor on Live TV

![Hub](screenshots/hub.jpg)

### Hub in Arabic — full right-to-left layout

![Hub in Arabic](screenshots/hub-ar.jpg)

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

- **Light Hub** — five large cards for Live TV, Movies, Series, Sports and Playlist, with the cursor starting on Live TV, on Lumora's gold-and-navy background. The Hub does no catalog discovery and loads no section in the background, so it opens fast and the remote stays responsive; hint buttons sit at the bottom with no bar behind them.
- **Sidebar** — Guide, Search, Favourites, Continue, Platforms, Kids, Change server, Settings and Profile, with nothing duplicated from the Hub cards. Platforms opens a light grid of streaming services matched from your own catalog; a platform's content loads only when you open it.
- **Continue Watching, Favourites and My Lists** — resume where you left off, keep favourites, and build your own custom lists per profile. A traceless **Guest** profile is available beside the family profiles.
- **All accounts** — with two or more sources, one gold banner merges every account into a single library: one card per title with backup copies from the other accounts.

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

### Sports — all sports

- **All sports** — live scores, fixtures and results with **Live / Today / Tomorrow / Yesterday** views and league grouping and filtering.
- **Where to Watch** — broadcast information from 365Scores for the countries you choose, matched against the channels in your own catalog so you can jump straight to a channel you actually have.
- **Reminders** that switch to the match at kickoff, favourite teams, and match details with venue and kickoff time in the TV's own timezone.

### Performance and cache

- **Full load once** — pressing an incomplete Movies or Series section loads it completely once, with a progress bar, percentage, item count, elapsed time and approximate remaining time, and opens it when loading and saving finish. Pressing Back returns to the Hub without cancelling; loading continues and saves in the background.
- **Disk-window browsing** — saved sections are stored in small blocks with a light index. Re-entering reads only the visible window (a few blocks in memory), so categories, search, sorting and filters work on very large catalogs without downloading again or holding the whole list in RAM.
- **Cache location** — internal TV storage keeps one account's cache; a USB drive keeps up to three. If the cache is set to USB and the drive is still becoming ready at startup, saving waits for it instead of failing, and a failed save says why instead of failing silently.
- **Light mode** — for weaker TVs, Light mode reduces background work. If the app crashes during startup, Light mode is switched on permanently and stays on across restarts until you turn it off in Settings.

### Profiles and Kids Quest

- **Family profiles** — each with its own favourites, custom lists, ordering and watch history, an avatar, and an optional **PIN**.
- **Who-is-watching** after every server choice, so the right profile is always active for the server you opened.
- **Kids Quest** — a dedicated children's area entered from the profiles or the sidebar, containing only age-appropriate channels, movies and cartoons matched by genre and rating, in Arabic and the app language. Leaving Kids Quest requires the **PIN**, with a lockout after repeated wrong attempts, and returns to the profiles — never straight into the adult interface.

### Search

- **Global search** across Live TV, Movies and Series in the current server, with an on-screen keyboard and text entry from your phone.

### Stalker portals

- **User-Agent presets** — Automatic, MAG, VLC, Chrome, IPTVSmartersPlayer, ExoPlayer, Lavf, Kodi, TiviMate, Smart STB or a custom value.
- **Automatic winner memory** — in Automatic mode Lumora tries identities until one works for your portal and remembers the winner for that account, so an account that only works with a specific identity keeps working without manual setup.
- **Built-in local helper** — Stalker runs through a helper inside the app, so no external phone bridge has to be installed or kept running.
- **Diagnostics** — a clear, readable report of handshake, profile and stream results to show exactly where a portal succeeds or refuses.
- Xtream and M3U sources never need a proxy or a bridge either.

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

- **No account data leaves the TV** except through features you enable, such as phone linking or crash reporting. The public release contains no live diagnostic session and sends no diagnostic reports.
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

**LumoraBridge** is the optional Android companion app for Lumora TV: the TvLink phone remote and the easiest way to send accounts, photos and backups to the TV. It is not required for Stalker portals, which run through the app's built-in local helper.

### Link the phone to the TV

1. Install LumoraBridge on your Android phone.
2. Put the phone and the TV on the **same Wi-Fi network or hotspot**.
3. On the TV, open the phone-linking screen and scan the QR code with LumoraBridge (**Scan TV QR**), or add the TV by code.

### What it does

- **Remote control** — D-pad, system and transport keys, CH +/−, VOL +/−, digit keys, live text typing, and one-tap quick buttons for Sports, Guide, Movies and Series. A sleep timer is built in.
- **Send accounts from the phone** — enter an Xtream, Stalker or M3U account once in the app and send it to the TV.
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
