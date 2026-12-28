# Flick-A-Verse

**A fast, ad-free Android TV series and reality show tracker built with Kotlin, Jetpack Compose, and Firebase.**

Track scripted series cleanly, log individual seasons for non-sequential reality shows, search your library with offline fuzzy matching, and share your watchlist via a 6-digit Friend ID.

> **Status:** Currently in **private beta testing** (`v3.5`). Not publicly released yet — reach out on [Instagram](https://instagram.com/Vansh._.patel31) or [GitHub](https://github.com/Flick-Works/Flick-A-Verse-Mobile) for early access.

---

## Features

- **Series & Reality Shows Modes** — Track scripted shows sequentially or toggle exact individual seasons for non-sequential reality shows.
- **Offline Fuzzy Search** — Typo-tolerant library search powered by in-app Levenshtein matching (e.g., *“braking bad”* finds *Breaking Bad*), zero server cost, instant offline results.
- **TVMaze Auto-Fill + LRU Cache** — Pull official posters, ratings, season counts, and synopses straight from TVMaze with 300ms debounce and in-memory caching.
- **6-Digit Friend ID Sharing** — Share a clean 6-digit ID so friends can browse your library in read-only mode.
- **Offline-First Local Cache** — Opens immediately from cached data and syncs seamlessly with Cloud Firestore.
- **Watchlist JSON Export** — Export your entire library (`flick-a-verse-backup.json`) anytime from Settings via Android's native document picker.
- **Custom Artwork Uploads** — Pick posters from gallery (auto-compressed on device) or paste an HTTPS URL.
- **Modern Editorial UI** — Dark/light themes, liquid-glass bottom navigation, smooth Compose animations, and a seamless Twitter/X-style splash transition.
- **Secure Authentication** — Google Sign-In (Credential Manager) and Email/Password auth with email verification and password reset.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Kotlin (JVM 17) |
| **UI** | Jetpack Compose · Material 3 · Liquid Glass Backdrop |
| **Backend & Auth** | Firebase Authentication · Cloud Firestore |
| **Networking & Media** | TVMaze REST API · Coil Image Loader |
| **Architecture** | Single-Activity Compose · Offline-First JSON Cache |
| **Target** | Android 8.0+ (`minSdk 26`, `targetSdk 35`, `compileSdk 36`) |

---

## Building From Source

1. Clone the repository:
   ```bash
   git clone https://github.com/Flick-Works/Flick-A-Verse-Mobile.git
   cd Flick-A-Verse-Mobile
   ```
2. Add your Firebase config at `app/google-services.json` *(gitignored)*.
3. *(Optional for signed release builds)* Create `keystore.properties` in the project root *(gitignored)*:
   ```properties
   storeFile=your-release-keystore.jks
   storePassword=your-store-password
   keyAlias=your-key-alias
   keyPassword=your-key-password
   ```
4. Build via Android Studio or Gradle:
   ```bash
   ./gradlew assembleDebug
   ./gradlew assembleRelease
   ```

> **Note:** For Google Sign-In to work on a signed release APK, register your keystore's `SHA-1` and `SHA-256` fingerprints in Firebase Console.

---

## Links

- **Website:** [flick-works.github.io/Flick-a-Verse-Website](https://flick-works.github.io/Flick-a-Verse-Website/)
- **Privacy Policy:** [privacy.html](https://flick-works.github.io/Flick-a-Verse-Website/privacy.html)
- **Terms & Conditions:** [terms.html](https://flick-works.github.io/Flick-a-Verse-Website/terms.html)
- **Instagram:** [@Vansh._.patel31](https://instagram.com/Vansh._.patel31)
- **X (Twitter):** [@FlickForReal69](https://x.com/FlickForReal69)

---

## License

Built by **Flick-Works**. Private beta — all rights reserved unless otherwise noted.
