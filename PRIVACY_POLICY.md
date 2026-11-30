# Coin Moino — Privacy Policy (English)

**Last Updated:** 2026-11-30  
**Application:** Coin Moino (`com.coinmoino.app`)  
**Platforms:** Android & iOS (Kotlin Multiplatform)  
**Data Controller / Developers:** Ömer Yavuzyiğit & Ertuğrul Koç — yavuzyigitomer52@gmail.com  
**Turkish Version:** [PRIVACY_POLICY_TR](PRIVACY_POLICY_TR)

---

### 1. Guest Mode & Optional Account
Coin Moino is built **guest-first**: you can browse live crypto, stock (BIST / US / Global / ETF / Index / Commodity), and forex markets, simulate multi-wallet trades, and view full portfolio analytics **without creating an account**.
- In Guest Mode, no personal data is collected by us or stored on any server; all your data stays encrypted on your device.
- No advertising ID (`AD_ID`), advertising SDK, analytics SDK, crash-reporting SDK, or third-party tracking is used — in Guest Mode or with an account.

### 2. Local Encrypted Storage
All local wallets, cash balances, double-entry ledger records, virtual limit orders, price alerts, and optional PIN digests (`PBKDF2-HMAC-SHA256`) are stored on-device with hardware-backed encryption:
- **Android:** SQLCipher AES-256 Room database + Google Tink AES-256-GCM backed by Android Hardware Keystore (`android:allowBackup="false"`).
- **iOS:** Apple Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, excluded from iCloud sync) and `NSFileProtectionComplete` local database vault.

### 3. Optional Account & Cloud Backup (Google Firebase)
Only if you voluntarily sign in with **Google** or **Email & Password** to back up your portfolio and sync it across devices, we process the following data:

| Data | Purpose | Required? |
|---|---|---|
| Email address | Sign-in, password reset, account identification | Yes |
| Firebase user ID (UID) | Linking your profile and backup to your account | Yes |
| Username | Unique account handle | Yes |
| Birth date | Verifying you are at least 13 years old | Yes |
| Gender | Optional profile field ("Prefer not to say" is the default) | No |
| Name & profile photo link (Google sign-in only) | Automatically provided by Google to Firebase Authentication | Only with Google sign-in |
| Portfolio backup (simulated wallets, cash balances, trade ledger, daily snapshots, virtual limit orders) | Cloud backup & cross-device sync | Yes, when you back up |

- **Service providers:** Data is processed by **Google Firebase** as our processor. Profile and portfolio data are stored in **Cloud Firestore, `europe-west3` (Frankfurt)**. Sign-in credentials are handled by **Firebase Authentication**, which Google operates on its global infrastructure (this may include servers outside the EU/Turkey). To prevent abuse, Google may process technical data such as your IP address when you sign in. See [Firebase Privacy & Security](https://firebase.google.com/support/privacy).
- **Security:** All traffic is encrypted in transit (HTTPS/TLS), and Firestore Security Rules ensure that only your own authenticated account can read or write your records.
- **No sale, no advertising:** Your data is never sold, rented, used for advertising, or shown to other users.
- **Under 13:** If the age check shows a user is under 13, the account and all related cloud data are deleted immediately.

### 4. Data Retention
- Account and backup data are kept **only while your account exists**.
- When you delete your account, your profile, username, and cloud backups are deleted immediately from Cloud Firestore, and your Firebase Authentication account is removed. Residual copies in Google's infrastructure backups are purged according to Google's standard deletion timelines.
- Local data on your device is kept until you delete it or uninstall the app.

### 5. Account & Data Deletion
You can permanently delete your account and all associated cloud data at any time:
- **In the app:** Settings → Account & Cloud Backup → Permanently Delete Account
- **Without the app:** follow the steps on our [Account Deletion page](ACCOUNT_DELETION) or email `yavuzyigitomer52@gmail.com` from your registered email address. Requests are completed within **30 days**.

### 6. Your Rights (GDPR & KVKK)
Depending on your location, you have the right to access, correct, export, or delete your personal data, to object to or restrict its processing, and to lodge a complaint with your data protection authority (e.g. KVKK in Turkey). The legal basis for processing account data is the performance of the optional backup service you request (and your consent where applicable). To exercise your rights, email `yavuzyigitomer52@gmail.com`.

### 7. Public Market Data APIs & SSL Pinning
Live public market quotes and charts are fetched directly over HTTPS/WSS with SPKI SHA-256 Certificate Pinning from Binance Public Market Data, Yahoo Finance Public Market Data, Frankfurter ECB, and Open ExchangeRate-API. No personal data is sent to market data endpoints (as with any internet request, these providers can see your IP address).

### 8. Children's Privacy & Financial Disclaimer
Coin Moino is not directed to children under the age of 13, and account creation is blocked for users under 13. All displayed market data and simulated wallet calculations are strictly informational and do **not** constitute investment advice, brokerage, or custody.

### 9. Changes to This Policy
We will update this page and the "Last Updated" date when our practices change. Significant changes will also be announced in the app's release notes.

### 10. Contact
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Email:** yavuzyigitomer52@gmail.com
- **Support:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
