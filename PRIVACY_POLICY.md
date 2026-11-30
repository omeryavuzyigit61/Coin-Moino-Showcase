# Coin Moino — Privacy Policy (English)

**Last Updated:** 2026-11-30  
**Application:** Coin Moino (`com.coinmoino.app`)  
**Platforms:** Android & iOS (Kotlin Multiplatform)  
**Turkish Version:** [PRIVACY_POLICY_TR](PRIVACY_POLICY_TR)

---

### 1. Guest Mode & Optional Account
Coin Moino is built **guest-first**: you can browse live crypto, stock (BIST / US / Global / ETF / Index / Commodity), and forex markets, simulate multi-wallet trades, and view full portfolio analytics **without creating an account**.
- In Guest Mode, **zero personal data** is collected or transmitted to any server.
- No advertising ID (`AD_ID`), ad SDK, or third-party behavioral tracking SDK is used.

### 2. Local Encrypted Storage
All local wallets, cash balances, double-entry ledger records, virtual limit orders, price alerts, and optional PIN digests (`PBKDF2-HMAC-SHA256`) are stored on-device with hardware-backed encryption:
- **Android:** SQLCipher AES-256 Room database + Google Tink AES-256-GCM backed by Android Hardware Keystore (`android:allowBackup="false"`).
- **iOS:** Apple Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, excluded from iCloud sync) and `NSFileProtectionComplete` local database vault.

### 3. Optional Cloud Backup & Authentication (Google Firebase)
Only if you voluntarily choose to sign in via **Google** or **Email & Password** to back up your portfolio and sync across devices:
- **Account Data Stored:** Email address, chosen username, birth date (for 13+ age verification), gender selection (optional — "Prefer not to say" is supported), and authentication provider (`Google` or `Email/Password`).
- **Portfolio Backup Stored:** Your simulated multi-wallet configuration, cash balances, trade ledger, daily equity snapshots, and virtual limit orders.
- **Infrastructure & Security:** Stored exclusively in **Google Firebase (Authentication & Cloud Firestore, `europe-west3` Frankfurt region)** over TLS 1.3 and protected by strict per-user Firestore Security Rules so only your authenticated UID can read or write your records.
- **No Sale or Advertising:** Your account and portfolio data are never sold, rented, shared with advertisers, or made visible to other users.

### 4. Permanent Account & Data Deletion
If you create an account, you may permanently delete your account, profile fields, username claim, and all cloud portfolio backups at any time directly inside the app:
- **Settings → Account & Cloud Backup → Permanently Delete Account**
- Or contact us at `yavuzyigitomer52@gmail.com` for deletion assistance.

### 5. Public Market Data APIs & SSL Pinning
Live public market quotes and charts are fetched directly over HTTPS/WSS with TLS 1.3 + SPKI SHA-256 Certificate Pinning from Binance Public Market Data, Yahoo Finance Public Market Data, Frankfurter ECB, and Open ExchangeRate-API. No personal data is sent to market data endpoints.

### 6. Children's Privacy & Financial Disclaimer
Coin Moino is not directed to children under the age of 13. All displayed market data and simulated wallet calculations are strictly informational and do **not** constitute investment advice, brokerage, or custody.

### 7. Contact
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Email:** yavuzyigitomer52@gmail.com
- **Support:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
