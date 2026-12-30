# Privacy Policy for cire

**Effective Date:** December 23, 2026 | **Version:** 2.0  
**App:** cire (`com.sicpla.musicplayer`) | **Developer:** 4shwik  
**Contact:** ciresupport@gmail.com | **Repo:** https://github.com/4shwik/cire-Releases

## 1. Scope & Offline-First Zero-Collection Standard
This Privacy Policy applies to the **cire** Android app (`com.sicpla.musicplayer`), including its background playback service, home-screen widget, and Android Auto integration. cire is offline-first and operates **no backend servers, accounts, analytics, ad SDKs, or automated crash trackers**. In alignment with Google Play Data Safety and global data-minimization standards, cire does **not** collect, sell, rent, or share personal identifiers, financial data, location, contacts, SMS, calendar, camera, microphone audio, advertising IDs (AAID), or your music library.

## 2. Native C++17 Audio Processing Privacy
All real-time DSP audio processing in `libsicpla_dsp.so` (10-band parametric EQ, AutoEq, limiter, dithering, crossfeed, spatial/reverb, spectrum) runs **100% in local device RAM**. cire does not request microphone permission (`RECORD_AUDIO`), does not fingerprint tracks, and never uploads audio off-device.

## 3. Data Stored Locally on Your Device
App state is stored strictly inside Android's private sandboxed storage (`DataStore` and internal files): playback/multi-queue state, EQ/DSP presets, playlists, excluded folders, local ID3 tag overrides, user-picked cover art/wallpapers, themes, launcher icon choice, local listening stats, temporary update APKs (`sicpla_ota_update.apk`), and user-initiated JSON backups. If enabled in your phone's Android settings, OS-level backup (`allowBackup="true"`) may include local preferences in your personal encrypted device backup.

## 4. Android Permissions Explained
- `READ_MEDIA_AUDIO` (Android 13+) / `READ_EXTERNAL_STORAGE` (Android 8–12): Scans and plays local audio files and metadata.
- `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: Sustains background and screen-off playback.
- `POST_NOTIFICATIONS`: Shows lock-screen and notification media controls.
- `WAKE_LOCK`: Prevents playback interruptions during screen-off listening.
- `INTERNET` & `ACCESS_NETWORK_STATE`: Used only for the optional features in Section 5; core playback works 100% offline.
- `REQUEST_INSTALL_PACKAGES` & non-exported `FileProvider`: Used solely when you manually tap **Download & Install** in Settings to hand a signed GitHub APK to Android's system installer.

## 5. Optional Network Features & Third-Party Services
Network calls occur only for:
1. **Update Checks (GitHub Releases):** Queries `api.github.com/repos/4shwik/cire-Releases/releases` using standard HTTP headers (no user/device IDs).
2. **Synced Lyrics (LRCLIB):** Sends only the active track's title, artist, album, and duration when opening Lyrics without a local `.lrc` file.
3. **Online Streams:** Connects only when you open free, open-license catalogs (e.g., Internet Archive).
4. **Playlist Importer:** Reads public track titles/artists to match local files—no third-party logins or copyrighted downloads.
5. **Voluntary Bug Reports:** Tapping **Report a Bug** opens your email app with an editable draft to `ciresupport@gmail.com` containing app version, device model, Android version, and theme. Emails are used strictly for support and never for marketing.
Third-party services (GitHub, LRCLIB, Internet Archive, email providers) may log standard IP/routing metadata under their own privacy policies.

## 6. Third-Party Open-Source Libraries
cire uses standard libraries (AndroidX Jetpack Compose, Media3 ExoPlayer, DataStore, OkHttp, Coil) solely for local UI, playback, storage, and optional HTTP requests—with zero analytics or ad beacons.

## 7. Data Retention, Portability & Deletion
Export playlists/settings anytime via **Make Backup** (JSON). Clear local data anytime inside the app, via **Android Settings → Apps → cire → Clear storage**, or by uninstalling cire (permanently deleting 100% of local data). To delete voluntary support emails, email `ciresupport@gmail.com` from the same address; verified requests are completed within 14 calendar days.

## 8. Security & Breach Notification
Keeping data offline eliminates developer server breaches. Official APKs are cryptographically signed so Android verifies integrity before updates—install only from official channels. If a breach ever affected voluntary support emails at `ciresupport@gmail.com`, we will notify affected users and authorities as required by law.

## 9. Children's Privacy
cire does not knowingly collect Personal Data from children under 13 (COPPA), 16 (GDPR), or 18 (India DPDP Act). Parents or guardians may contact `ciresupport@gmail.com` to immediately erase any email sent by a minor.

## 10. International Privacy Rights & Legal Compliance
- **EEA, UK & Switzerland (GDPR / UK GDPR / FADP):** Lawful basis for voluntary support emails is Consent / Legitimate Interest (Art. 6(1)(a)/(f)). You retain rights of access, rectification, erasure, restriction, portability, objection, consent withdrawal, and DPA/ICO complaint. Zero automated profiling (Art. 22).
- **United States (CCPA/CPRA, VCDPA, CPA, CTDPA, UCPA, TDPSA, OCPA):** Zero sale or cross-context sharing of Personal Information, zero Sensitive Personal Information collection, and full non-discrimination rights.
- **India (DPDP Act, 2023):** No remote digital personal data collection. Data Principals may request summary, correction, erasure, consent withdrawal, nomination, or grievance redressal via `ciresupport@gmail.com`.
- **Brazil (LGPD Art. 18), Canada (PIPEDA), Australia (Privacy Act 1988 / APPs), Japan (APPI) & South Korea (PIPA):** Full alignment with data minimization, purpose limitation, access, correction, and deletion rights via `ciresupport@gmail.com`.

## 11. Cross-Border Transfers, DNT/GPC & Verification
No systematic cross-border transfers occur because app data stays on-device; optional external requests or emails transit servers under those providers' policies. Because cire performs zero tracking, it automatically honors Do Not Track (DNT) and Global Privacy Control (GPC). Email deletion requests are verified strictly by matching the sender's email address.

## 12. Changes, Severability & Language
Updates will be posted at `https://github.com/4shwik/cire-Releases/blob/main/PRIVACY_POLICY.md` with a new date before any future cloud/monetization features launch. If any clause is held unenforceable, the rest remain in effect. English is the authoritative text.

## 13. Voice Control and Recording
Microphone (RECORD_AUDIO): Used solely for the optional, user-toggleable "Hey C" voice assistant while the app is open; audio is processed through your device's speech recognition service to execute playback commands and is never recorded, stored, or transmitted to cire servers.

## 14. Contact & Grievance Officer
- **Developer / Grievance Contact:** 4shwik  
- **Email:** ciresupport@gmail.com (target response: within 14 calendar days)  
- **Official Page:** https://github.com/4shwik/cire-Releases
