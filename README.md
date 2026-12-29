<div align="center">

# Flick-A-Verse

**A fast, ad-free Android TV series and reality show tracker built with Kotlin, Jetpack Compose, and Firebase.**

<p>
  <img src="https://img.shields.io/badge/Version-v3.5%20Private%20Beta-e50914?style=for-the-badge" alt="Version v3.5 Private Beta" />
  <img src="https://img.shields.io/badge/Kotlin-JVM%2017-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Ads-None-111827?style=for-the-badge" alt="Ad-Free" />
</p>

<p>
  <a href="https://vansh-patel31.github.io/Flick-a-Verse-Website/">
    <img src="https://img.shields.io/badge/Website-Flick--A--Verse-000000?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" />
  </a>
  <a href="https://instagram.com/Vansh._.patel31">
    <img src="https://img.shields.io/badge/Instagram-%40Vansh.\_.patel31-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://x.com/FlickForReal69">
    <img src="https://img.shields.io/badge/X-%40FlickForReal69-000000?style=flat-square&logo=x&logoColor=white" alt="X" />
  </a>
</p>

</div>

---

> **Status:** Currently in **private beta testing** (`v3.5`). Not publicly released yet — reach out on [Instagram](https://instagram.com/Vansh._.patel31) or [GitHub](https://github.com/Vansh-Patel31/Flick-A-Verse-Mobile) for early access.

## Features

- **Series & Reality Shows Modes** — Track scripted shows sequentially or toggle exact individual seasons for non-sequential reality shows.
- **Offline Fuzzy Search** — Typo-tolerant library search powered by in-app Levenshtein matching (e.g., *“braking bad”* finds *Breaking Bad*), zero server cost, instant offline results.
- **TVMaze Auto-Fill + LRU Cache** — Pull official posters, ratings, season counts, and synopses straight from TVMaze with 300ms debounce and in-memory caching.
- **6-Digit Friend ID Sharing** — Share a clean 6-digit ID so friends can browse your library in read-only mode.
- **Offline-First Local Cache** — Opens immediately from cached data and syncs seamlessly with Cloud Firestore.
- **Watchlist JSON Export** — Export your entire library (`flick-a-verse-backup.json`) anytime from Settings via Android's native document picker.
- **Custom Artwork Uploads** — Pick posters from gallery (auto-compressed on device) or paste an HTTPS URL.
- **Modern Editorial UI** — Dark/light themes, liquid-glass bottom navigation, smooth Compose animations, and a seamless splash transition.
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
   git clone https://github.com/Vansh-Patel31/Flick-A-Verse-Mobile.git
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

## Legal

<p>
  <a href="https://vansh-patel31.github.io/Flick-a-Verse-Website/privacy.html">
    <img src="https://img.shields.io/badge/Privacy%20Policy-Read%20Now-111827?style=for-the-badge&logo=shield&logoColor=white" alt="Privacy Policy" />
  </a>
  <a href="https://vansh-patel31.github.io/Flick-a-Verse-Website/terms.html">
    <img src="https://img.shields.io/badge/Terms%20%26%20Conditions-Read%20Now-111827?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Terms & Conditions" />
  </a>
</p>

- [Privacy Policy](https://vansh-patel31.github.io/Flick-a-Verse-Website/privacy.html)
- [Terms & Conditions](https://vansh-patel31.github.io/Flick-a-Verse-Website/terms.html)

---

<div align="center">

Built by **Vansh-Patel31** · Private Beta · All rights reserved unless otherwise noted.

</div>
