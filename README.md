# Global TMDB CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![Shortcode](https://img.shields.io/badge/Shortcode-tmdbhub-10B981?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-plugin/stargazers)
[![Issues & Requests](https://img.shields.io/badge/Issues%20%26-Requests-EC4899?style=for-the-badge)](https://github.com/streamcraftlabs/cloudstream-plugin/issues/new/choose)

Unified **TMDB** extension (**TMDBStream**) for **CloudStream** providing global Movies, TV Series, Asian Dramas, and Anime up to **4K (2160p)** from 7 concurrent sources (**VidRock**, **VidNest**, **VidLink**, **VixSrc**, **KissKH**, **Asiaflix**, and **HiAnime**) with built-in multi-language subtitles.

> **Other CloudStream Repositories:** **[TMDBKids](https://github.com/streamcraftlabs/cloudstream-kids-plugin)** (`tmdbkids` — Family & Kids `G/PG/PG-13`) · **[TMDBIndo](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin)** (`tmdbindo` — TMDB catalog with Indonesian subtitles) · **[IndoSub CloudStream](https://github.com/streamcraftlabs/indosub-cloudstream-plugin)** (`subindocs` — Standalone Indonesian subtitle extensions)

---

## Support This Project

If you find **TMDBStream** useful, please consider giving this repository a **⭐ Star** on GitHub so more users can discover it!

### Card / Google Pay / Apple Pay / PayPal (Instant)

[![Support via SociaBuzz](https://img.shields.io/badge/Donate-Card%20%2F%20GPay%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/support)

Instant checkout via **Google Pay**, **Apple Pay**, **Visa / Mastercard**, **PayPal**, or regional e-wallets *(no account required)*: **[sociabuzz.com/craftlabdigital/support](https://sociabuzz.com/craftlabdigital/support)**

### Crypto (BTC / USDT)

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |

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

All sources run concurrently inside **TMDBStream** and fetch their **own independent subtitle tracks** to ensure proper playback synchronization.

| Source | Media Types | Built-in Subtitles |
|---|---|---|
| **VidRock** | Movies, TV Series, Anime | Multi-language |
| **VidNest** | Movies, TV Series | Multi-language |
| **VidLink** | Movies, TV Series | Multi-language |
| **VixSrc** | Movies, TV Series | Multi-language |
| **KissKH** | Asian Movies & Series *(KR / JP / CN / TH)* | Multi-language |
| **Asiaflix** | Asian Movies & Series *(KR / JP / CN / TH)* | Multi-language |
| **HiAnime** | Anime *(TMDB → AniList)* | Multi-language |

---

## Key Features

- **Unified TMDB Catalog, Asian & Genre Categories:** Clean TMDB home categories (`Popular Movies`, `Popular Series`, `Top Movies`, `Top Series`, `Action`, `Comedy`, `Crime`, `Family`, `Horror`, `Music`, `Sci-Fi`, `Thriller`, `Animation`, `Korean Movies`, `Korean Series`, `Japanese Movies`, `Japanese Series`, `Chinese Movies`, `Chinese Series`, `Indonesian Movies`, `Hindi Movies`, `Anime`, plus `Search`) with automatic TMDB → AniList / Asian drama matching and absolute/seasonal episode mapping.
- **Strict Original-Voice Filtering:** Automatically filters out regional/dubbed mirrors and selects only sources matching the title's original audio language.
- **Native On-Device Decryption:** Runs AES-256-GCM, AES-128-CBC (streams & subtitles), SHA-256, and XSalsa20-Poly1305 directly inside Android without any external server.
- **Smart Quality Filtering & Deduplication:** Prioritizes **2160p (4K)**, **1080p**, **720p**, **480p**, and **Auto** with zero duplicate sources or resolutions.
- **Built-in Multi-Language Subtitles:** Attaches clean, normalized soft subtitles from active video sources only (capped per language per provider), automatically reads CloudStream's **Settings → Subtitles** (*Auto-select* & *Download languages*), and always labels results in `[Source] Language` format with top-source prioritization (`*`).
- **Cross-Device Cloud Sync (End-to-End Encrypted):** Built-in **AES-256-GCM** encrypted sync dedicated exclusively to **TMDBStream** (devices must run **TMDBStream**). Sync watch history, continue-watching resume positions, library, **TMDBStream** settings, CloudStream settings, and saved logins across phones, tablets, and Android TV using a short **Sync Key** (`XXXX-XXXX-XXXX`), QR Code, or **8-digit TV pairing code** (no account required). Device-specific UI & layout settings always stay local so phone and TV layouts never clash.

---

## Optional Settings

In **CloudStream → Settings → Extensions → Global TMDB CloudStream → TMDBStream (Settings icon)**, you can optionally configure:
- **Cloud Sync:** Set up a new short **Sync Key** (`XXXX-XXXX-XXXX`), connect an existing key, or pair an Android TV by scanning a **QR Code** or entering an 8-digit code. Toggle each sync category independently (*Watch History & Library*, *TMDBStream Settings*, and *CloudStream App Settings & Logins*).
- **Digital Releases Only:** Toggle on/off to show only movies with Digital/Physical releases and aired series across both the home page and search *(enabled by default; refresh the home page after changing)*.
- **Auto-Select Subtitle Priority:** Automatically prioritize subtitles matching the top video source (`Auto`), lock a preferred provider (`VidNest`, `VidRock`, `VidLink`, `HiAnime`, `KissKH`, `Asiaflix`), or sort purely alphabetically (`None`). Labels always follow the `[Source] Language` format (with `*` on the priority source).
- **VidRock / VidNest / VidLink / VixSrc Custom Mirror URL:** Override default domains if blocked by your ISP.
- **Use Built-in Stream Proxy (VidLink):** Enable only if direct VidLink playback fails on your network.

---

## Troubleshooting & Community

- **Update Cache / SHA-256 Mismatch:** CloudStream caches extension manifests for ~15 minutes. If you see a `DigestException` right after a new release, wait ~15 minutes or go to Android **App Info → CloudStream → Force Stop → Clear Cache** and update again.
- **Subtitle Filtering:** To show only your preferred languages in the player, configure **Settings → Subtitles → Auto select language / Download languages** in CloudStream — **TMDBStream** reads those preferences automatically.
- **ISP Domain Blocks:** Set a working mirror domain inside the plugin's Settings dialog if a source is blocked by your network.
- **Bug Reports & Requests:** Encountered a broken title or stream error? Feel free to open an issue on the [Issues page](https://github.com/streamcraftlabs/cloudstream-plugin/issues).

