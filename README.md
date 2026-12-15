<div align="center">

# 📥 FLUXOR — Premium Downloader

**Android downloader for Facebook, YouTube, Instagram, TikTok, X, Pinterest, Spotify, SoundCloud, Reddit, Snapchat, MediaFire, APK search and YouTube search.**
Built with plain **Java 7 + XML** (no Kotlin, no Jetpack), no third-party libraries.

![Platform](https://img.shields.io/badge/platform-Android%205%2B-3DDC84)
![Language](https://img.shields.io/badge/language-Java%207-orange)
![Status](https://img.shields.io/badge/status-early%20beta-yellow)
![License](https://img.shields.io/badge/license-personal%20use-lightgrey)

[සිංහල](#-සිංහල) · [English](#-english)

</div>

---

## 🇱🇰 සිංහල

### ✨ මොකක්ද මේ FLUXOR?
FLUXOR කියන්නේ Android app එකක්. Link එකක් paste කළාම ඒ platform එක **auto select** වෙලා, media එක fetch කරලා, preview එක පෙන්වලා, `Downloads` folder එකට download කරන්න පුළුවන්.

### 🚀 Features
| Feature | විස්තරය |
|---|---|
| **Auto platform detect** | Link එක paste කළාම Facebook / YouTube / Instagram / TikTok / X තෝරයි. Other platforms ත් තෝරයි. |
| **Preview player** | Video එක 9:16 / 16:9 ratio එකෙන් ම පෙන්වයි, play කරන්න පුළුවන්. |
| **YouTube MP4 / MP3** | Quality (360p–1080p / Best) හෝ MP3 තෝරලා download කරන්න පුළුවන්. |
| **Download manager** | Pause, Resume, Remove. Progress bar + MB / MB. App restart වුණාට downloads නැතිවෙන්නේ නෑ. |
| **Downloads folder** | සියල්ල `Downloads` folder එකට save වෙනවා. Done වුණ file එක tap කළාම gallery / video app එකෙන් open වෙනවා. |
| **Search pages** | APK search සහ YouTube search, icons සමග results. |
| **Settings** | Default / Orange theme, default format & quality, open after download, share, reset. |
| **Live UI** | Liquid-glass style UI, animated blobs, GIF background on pop-ups. |
| **Admin bot (optional)** | `/broad` notifications සහ `/dump` (ඔබේ Telegram bot එක හරහා). |

### 🧭 Project structure
```
Fluxor/
├── app/src/main/
│   ├── java/com/shanz/fluxor/
│   │   ├── MainActivity.java     # UI, download flow, history, settings
│   │   ├── ApiConfig.java        # every API endpoint lives here
│   │   ├── FileDownloader.java   # own HTTP downloader (pause / resume / cancel)
│   │   ├── BotApi.java           # Telegram: new user, feedback
│   │   ├── BotPoller.java        # Telegram: /broad notifications, /dump
│   │   ├── PollReceiver.java     # 15-minute alarm for BotPoller
│   │   ├── GlassDrawable.java    # custom liquid-glass background
│   │   ├── GifView.java          # GIF decoder for pop-up backgrounds
│   │   ├── CoverVideoView.java   # video that keeps its ratio
│   │   ├── BlurHelper.java       # background blur (Android 12+)
│   │   └── FxToggle.java, FillView.java, MaxHeightScrollView.java, HeroVideoView.java
│   ├── res/layout/               # activity_main.xml, item_history.xml, item_platform.xml
│   ├── res/drawable*/            # icons, backgrounds
│   ├── res/raw/                  # hero video, dev card GIF, font
│   └── AndroidManifest.xml
├── app/build.gradle
└── build.gradle, settings.gradle, gradlew
```

### 🛠 Build (Android Studio)
1. Repo එක clone කරන්න, Android Studio එකෙන් open කරන්න.
2. `local.properties` එකේ `sdk.dir=` ඔබේ Android SDK path එක දෙන්න (මේ file එක git එකට යන්නේ නෑ).
3. Build → **Build Bundle(s) / APK(s)** → **Build APK(s)**.

**Termux / Aide-Pro:** APK build එක Aide-Pro එකෙන් කරන්න පුළුවන්. Termux එකේ Gradle build එක heavy නිසා Android Studio ප්‍රියයි.

### 🔐 Telegram bot setup
`BotApi.java` සහ `BotPoller.java` වල bot token සහ chat id තියෙනවා. Public repo එකක් නම් **ඒවා rotate කරන්න** (`@BotFather` → `/revoke`) සහ code එකෙන් අයින් කරන්න. Bot feature එක නැතිව app එක වැඩ කරනවා.

### 🐞 Known issues, bugs සහ API errors
මේ පළමු project එක නිසා මේවා තවමත් තියෙනවා:
- **Bot token එක code එකේ තියෙනවා.** ලේසියි, නමුත් public repo එකක් නම් අන්තරායකාරියි. (ඉහත setup බලන්න.)
- **Telegram `/dump` සහ `/broad`** — app එක විවෘත කළ විට හෝ විනාඩි 15 කට වරක් විතරයි check කරන්නේ. ක්ෂණික නෙවෙයි.
- **Telegram updates** පැය 24 කට පසු අතුරුදහන් වෙනවා.
- **YouTube MP4** — API එක සමහර videos වලට MP4 නොදෙයි (audio විතරයි). එවිට "MP4 is not available" කියනවා.
- **API errors** (HTTP 4xx/5xx, network) — "UNDER CONSTRUCTION" pop-up එකක් පෙන්වනවා. ඒ API endpoints තාවකාලිකව නැති වෙන්න පුළුවන්.
- **Streaming video stutter** — network stream එකක් නිසා සමහර විට play වෙද්දී jump වෙනවා.
- **Background blur** Android 12+ වලට විතරයි. පැරණි devices වලට dark dim විතරයි.
- **Android 10+ storage** — `Downloads` වලට save වෙනවා, නමුත් පැරණි (API ≤ 28) devices වලට storage permission දීමට ඉල්ලයි.
- **Targets:** `minSdk 19`, `targetSdk 26`. නවතම Android වල කොටසක් behaviour වෙනස් විය හැක.
- **Testing:** unit tests නැත. Device-tested නැත (emulator/phone පරීක්ෂාව ඔබ කරන්න).

### 🤝 Contribute / Report
Bug එකක් දැක්කොත් **Issues** tab එකේ විස්තරයත් screenshot එකත් දාන්න. Pull requests welcome.

---

## 🇬🇧 English

### ✨ What is FLUXOR?
FLUXOR is an Android app. Paste a link, the platform is **auto-selected**, the media is fetched and previewed, and you can download it into your `Downloads` folder.

### 🚀 Features
| Feature | Description |
|---|---|
| **Auto platform detect** | Pasting a link selects Facebook / YouTube / Instagram / TikTok / X, and the Other platforms too. |
| **Preview player** | Videos keep their real ratio (9:16 or 16:9) and play inline. |
| **YouTube MP4 / MP3** | Choose quality (360p–1080p / Best) or MP3. |
| **Download manager** | Pause, resume, remove, live progress with MB / MB. Downloads survive app restarts. |
| **Downloads folder** | Everything saves to `Downloads`. Tap a finished item to open it in the gallery / video app. |
| **Search pages** | APK search and YouTube search with thumbnails. |
| **Settings** | Default / Orange theme, default format and quality, open-after-download, share, reset. |
| **Liquid-glass UI** | Animated blobs, glass cards, GIF backgrounds on pop-ups. |
| **Admin bot (optional)** | `/broad` notifications and `/dump` via your own Telegram bot. |

### 🛠 Build
```bash
git clone https://github.com/<your-user>/fluxor-lk.git
# open in Android Studio, set sdk.dir in local.properties, then Build > Build APK(s)
```
Requirements: JDK 8+ (project source is Java 7 compatible), Android SDK with build-tools 33.0.0.

### 🐞 Known issues & API errors
This is an early beta. Current limitations:
- Bot token is in source code (see **Telegram bot setup** above). Rotate it before publishing a public repo.
- `/dump` and `/broad` are read on app start and every 15 minutes, not in real time. Telegram keeps updates for 24 h only.
- YouTube MP4 is not available for every video (the API may return audio only).
- API failures show an "Under Construction" pop-up; endpoints may be temporarily down.
- Streamed video may stutter on slow networks.
- Background blur needs Android 12+.
- Storage permission is requested on Android 6–9.
- No automated tests; not yet verified across many devices.

### ⚖️ Disclaimer
Use FLUXOR only for content you have the right to download. Respect each platform's terms of service and copyright law. The app is provided as-is, with no warranty.

---

<div align="center">
Made with ❤️ by <b>SHANZ</b> · API by <b>HashuZz</b>
</div>
