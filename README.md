# Global TMDB CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![Shortcode](https://img.shields.io/badge/Shortcode-tmdbhub-10B981?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-plugin/stargazers)

Unified **TMDB** extension (**TMDBStream**) for **CloudStream** providing global Movies, TV Series, Asian Dramas, and Anime up to **4K (2160p)** from 7 concurrent sources (**VidRock**, **VidNest**, **VidLink**, **VixSrc**, **KissKH**, **Asiaflix**, and **HiAnime**) with built-in multi-language subtitles.

> Looking for a family-friendly version for kids & families (G / PG / PG-13, Disney & Pixar, DreamWorks, Studio Ghibli, Kids Anime)? Check out **[TMDBKids](https://github.com/streamcraftlabs/cloudstream-kids-plugin)** (shortcode: `tmdbkids`).

---

## Support This Project

If you find **TMDBStream** useful, please consider giving this repository a **⭐ Star** on GitHub so more users can discover it!

You can also support ongoing development and maintenance via Crypto (**BTC / USDT**):

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |
| **Solana** | `USDT` | `HfRDYtX3VFFBDc2pp4YPX3Pfpd1HeCyisJ2nLe4J6S4P` | <img src="assets/usdt-solana-qr.png" alt="USDT Solana QR Code" width="140"> |

---

## Installation in CloudStream

**Option 1 — 1-Click Install (Android phones & tablets):**

[![Install in CloudStream](https://img.shields.io/badge/1--Click%20Install-CloudStream-2563EB?style=for-the-badge)](https://streamcraftlabs.github.io/cloudstream-plugin/)

**Option 2 — Manual Install (Android TV & Mobile):**

1. Open the **CloudStream** app on your Android phone, tablet, or Android TV.
2. Go to **Settings** → **Extensions** → **Add repository**.
3. Enter the **Shortcode**:

```text
tmdbhub
```

*(Or paste the full repository URL directly:)*

```text
https://raw.githubusercontent.com/streamcraftlabs/cloudstream-plugin/builds/repo.json
```

4. Open the **Global TMDB CloudStream** repository and install **TMDBStream**.
5. Updates are built and published automatically via CI whenever a new version is released.

---

## Included Sources

All sources run concurrently inside **TMDBStream**. Subtitle tags only appear for **original subtitles provided by active video sources** (no external aggregator fallbacks) plus optional **`[SubDL]`** tracks when you log in to a free SubDL account.

| Source | Media Types | Built-in Subtitles |
|---|---|---|
| **VidRock** | Movies, TV Series, Anime | — *(use SubDL)* |
| **VidNest** | Movies, TV Series | Original *(Multi-language)* |
| **VidLink** | Movies, TV Series | Original *(Multi-language)* |
| **VixSrc** | Movies, TV Series | Embedded HLS *(Multi-language)* |
| **KissKH** | Asian Movies & Series *(KR / JP / CN / TH)* | Original *(Multi-language)* |
| **Asiaflix** | Asian Movies & Series *(KR / JP / CN / TH)* | Original *(Multi-language)* |
| **HiAnime** | Anime *(TMDB → AniList)* | Original *(Multi-language)* |

---

## More Subtitles with SubDL (Optional)

**What is SubDL?** SubDL is a free multi-language subtitle database (successor to Subscene) with broad coverage across movies, series, and dramas — including Indonesian, English, and dozens of other languages.

**Why log in?** Not every video source carries built-in subtitles or your preferred language. Connecting a free SubDL account unlocks sync-filtered **`[SubDL]`** subtitles (release-type filtering, HLS duration checks, and timing cross-checking against embedded/original tracks when available) right inside the player alongside original source tracks.

**How to connect (pick either option):**
1. **CloudStream Settings (Recommended):** Go to **CloudStream → Settings → Account → SubDL** and log in with your free SubDL account — **TMDBStream** detects it automatically.
2. **TMDBStream Settings:** Open **TMDBStream Settings → SubDL Account → Login SubDL** (you can log in with email/password or paste your API key; your password is never stored).

> Don't have an account yet? Sign up for free at [subdl.com/panel/register](https://subdl.com/panel/register). Without logging in, **TMDBStream** continues working normally with original source subtitles only.

---

## Key Features

- **Unified TMDB Catalog, Asian & Genre Categories:** Clean TMDB home categories (`Popular Movies`, `Popular Series`, `Top Movies`, `Top Series`, `Action`, `Comedy`, `Crime`, `Family`, `Horror`, `Music`, `Sci-Fi`, `Thriller`, `Animation`, `Korean Movies`, `Korean Series`, `Japanese Movies`, `Japanese Series`, `Chinese Movies`, `Chinese Series`, `Indonesian Movies`, `Anime`, plus `Search`) with automatic TMDB → AniList / Asian drama matching and absolute/seasonal episode mapping.
- **Strict Original-Voice Filtering:** Automatically filters out regional/dubbed mirrors and selects only sources matching the title's original audio language.
- **Native On-Device Decryption:** Runs AES-256-GCM, AES-128-CBC (streams & subtitles), SHA-256, and XSalsa20-Poly1305 directly inside Android without any external server.
- **Smart Quality Filtering & Deduplication:** Prioritizes **2160p (4K)**, **1080p**, and **720p** *(with safe fallback to the highest available resolution when only SD is present)* with zero duplicate sources or resolutions.
- **Original & SubDL Multi-Language Subtitles:** Shows only original subtitles from active video sources plus optional sync-filtered **`[SubDL]`** tracks (capped per language per source, always labeled `[Source] Language`), and automatically reads CloudStream's **Settings → Subtitles** (*Auto-select* & *Download languages*).

---

## Optional Settings

In **CloudStream → Settings → Extensions → Global TMDB CloudStream → TMDBStream (Settings icon)**, you can optionally configure:
- **SubDL Account:** Log in with a free SubDL account (or paste an API key) to enable sync-filtered **`[SubDL]`** subtitles. If you already logged in under **CloudStream → Settings → Account → SubDL**, it connects automatically.
- **Digital Releases Only:** Toggle on/off to show only movies with Digital/Physical releases and aired series across both the home page and search *(enabled by default; refresh the home page after changing)*.
- **Auto-Select Subtitle Priority:** Automatically prioritize subtitles matching the top video source (`Auto`), lock a preferred source (`SubDL`, `VidNest`, `VidLink`, `HiAnime`, `KissKH`, `Asiaflix`), or sort purely alphabetically (`None`). Labels always follow the `[Source] Language` format (with `*` on the priority source).
- **VidRock / VidNest / VidLink / VixSrc Custom Mirror URL:** Override default domains if blocked by your ISP.
- **Use Built-in Stream Proxy (VidLink):** Enable only if direct VidLink playback fails on your network.

---

## Troubleshooting & Community

- **Update Cache / SHA-256 Mismatch:** CloudStream caches extension manifests for ~15 minutes. If you see a `DigestException` right after a new release, wait ~15 minutes or go to Android **App Info → CloudStream → Force Stop → Clear Cache** and update again.
- **Subtitle Filtering:** To show only your preferred languages in the player, configure **Settings → Subtitles → Auto select language / Download languages** in CloudStream — **TMDBStream** reads those preferences automatically.
- **ISP Domain Blocks:** Set a working mirror domain inside the plugin's Settings dialog if a source is blocked by your network.
- **Bug Reports & Requests:** Encountered a broken title or stream error? Feel free to open an issue on the [Issues page](https://github.com/streamcraftlabs/cloudstream-plugin/issues).

