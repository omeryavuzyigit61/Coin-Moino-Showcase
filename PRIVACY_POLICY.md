# Coin Moino — Privacy Policy (English)

**Last Updated:** 2026-12-02  
**Application:** Coin Moino (`com.coinmoino.app`)  
**Platforms:** Android & iOS (Kotlin Multiplatform)  
**Data Controller / Developers:** Ömer Yavuzyiğit & Ertuğrul Koç — pandadombik@gmail.com  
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
- **Home-screen widget:** shows the prices of your favourite coins. Your portfolio value appears on it only if you turn on *Settings → Show portfolio value in widget*, and never while privacy mode is on.

### 3. Optional Real Portfolio (stored only on this device)
You can add your real investments to compare them with the simulator. This feature is optional and **read-only**: the app cannot trade, transfer or withdraw.
- **Exchange connections (Binance, BtcTurk, OKX, Bybit, Kraken):** you paste an API key you created yourself (plus the passphrase for OKX). The key is stored encrypted in the device keystore and is used only to sign read requests sent **directly to that exchange's official API** (`api.binance.com`, `api.btcturk.com`, `www.okx.com` or `tr.okx.com`, `api.bybit.com` or `api.bybit.tr`, `api.kraken.com`) to read your balances (and, for Binance and BtcTurk, trade history). The app refuses keys that can trade or withdraw: it reads the key's permissions on Binance, OKX and Bybit, and on Kraken it sends two harmless check requests (an order *validation* that is never placed and a withdrawal-fee lookup for a non-existent withdrawal address; nothing is traded or moved). BtcTurk does not expose key permissions, so please create a read-only key there.
- **Watched addresses (Bitcoin, Ethereum):** you can paste a public receive address to see its balance. A private key or recovery phrase is never requested. The address is stored encrypted on the device and is sent only to public blockchain services to read its balance: `mempool.space` (fallback `blockstream.info`) for Bitcoin and the public Ethereum nodes `ethereum-rpc.publicnode.com` (fallback `eth.drpc.org`) for Ethereum (ETH plus USDT, USDC, DAI and WBTC). Like any website, these services can see the address you look up and your IP address.
- **CSV import and manual entries:** trade records you import or type in.
- **Where it is kept:** balances, trades, keys and watched addresses stay in the encrypted local database/keystore. They are **never sent to Coin Moino servers and are not included in the cloud backup.**
- **Removal:** remove an account in the Real Portfolio screen to delete its key and records; uninstalling the app deletes everything.
- To value these holdings and calculate real (inflation-adjusted) returns, the app reads public prices (see section 9). No personal data is sent with those requests.

### 4. Optional Account & Cloud Backup (Google Firebase)
Only if you voluntarily sign in with **Google**, **Apple** (iOS) or **Email & Password** to back up your portfolio and sync it across devices, we process the following data:

| Data | Purpose | Required? |
|---|---|---|
| Email address | Sign-in, password reset, account identification | Yes |
| Firebase user ID (UID) | Linking your profile and backup to your account | Yes |
| Username | Unique account handle | Yes |
| Birth date | Verifying you are at least 13 years old | Yes |
| Gender | Optional profile field ("Prefer not to say" is the default) | No |
| Name & profile photo link (Google sign-in only) | Automatically provided by Google to Firebase Authentication | Only with Google sign-in |
| Name and email address (Apple sign-in, iOS only) | Provided by Apple on first sign-in; you may choose Apple's "Hide My Email" relay address | Only with Apple sign-in |
| Portfolio backup (simulated wallets, cash balances, trade ledger, daily snapshots, virtual limit orders) | Cloud backup & cross-device sync | Yes, when you back up |

- **Live sync between your devices:** while you are signed in and the app is open, it checks the backup's last-change time about every 90 seconds and whenever you return to the app, and downloads the newer version when another of your devices changed it. If two devices changed different data, nothing is overwritten: sync pauses and you choose which version to keep. Nothing runs in the background for this.
- **Service providers:** Data is processed by **Google Firebase** as our processor. Profile and portfolio data are stored in **Cloud Firestore, `europe-west3` (Frankfurt)**. Sign-in credentials are handled by **Firebase Authentication**, which Google operates on its global infrastructure (this may include servers outside the EU/Turkey). To prevent abuse, Google may process technical data such as your IP address when you sign in. See [Firebase Privacy & Security](https://firebase.google.com/support/privacy).
- **Security:** All traffic is encrypted in transit (HTTPS/TLS), and Firestore Security Rules ensure that only your own authenticated account can read or write your records (league entries you publish are readable by everyone but writable only by you).
- **No sale, no advertising:** Your data is never sold, rented or used for advertising. Nothing is shown to other users, except the anonymous league score you choose to publish (see section 5).
- **Under 13:** If the age check shows a user is under 13, the account and all related cloud data are deleted immediately.

### 5. Optional Monthly League (public, anonymous)
The Monthly League is opt-in and uses a separate simulated wallet. Data is published **only when you tap "Publish My Score"** while signed in.
- **What is published:** an anonymous handle derived from your account ID (e.g. `#4F2A9C`), your Firebase user ID (as the record's technical identifier), the month, your simulated return %, trade count and win rate.
- **What is never published:** your username, email address, birth date, gender or portfolio details.
- **Who can see it:** anyone using the app, including people without an account.
- **Removal:** all of your league entries for every month are deleted when you delete your account, or on request at `pandadombik@gmail.com`.
- League results are simulated, carry no prizes and are not investment advice.

### 6. Data Retention
- Account and backup data are kept **only while your account exists**.
- When you delete your account, your profile, username, league entries and cloud backups are deleted immediately from Cloud Firestore, and your Firebase Authentication account is removed. Residual copies in Google's infrastructure backups are purged according to Google's standard deletion timelines.
- Local data on your device is kept until you delete it or uninstall the app.

### 7. Account & Data Deletion
You can permanently delete your account and all associated cloud data, including all league entries, at any time:
- **In the app:** Settings → Account & Cloud Backup → Permanently Delete Account
- **Without the app:** follow the steps on our [Account Deletion page](ACCOUNT_DELETION) or email `pandadombik@gmail.com` from your registered email address. Requests are completed within **30 days**.

### 8. Your Rights (GDPR & KVKK)
Depending on your location, you have the right to access, correct, export, or delete your personal data, to object to or restrict its processing, and to lodge a complaint with your data protection authority (e.g. KVKK in Turkey). The legal basis for processing account data is the performance of the optional backup service you request (and your consent where applicable). To exercise your rights, email `pandadombik@gmail.com`.

### 9. Market Data Providers & Network Security
The app loads public market data directly from these providers. No personal data is sent to them (except the read-only exchange requests you set up yourself, described in section 3); as with any internet request, they can see your IP address.
- **Binance** (spot prices, charts, order book; futures funding rate and open interest) and **Yahoo Finance** (stock prices, charts, dividends, valuation figures such as P/E and P/B; for the valuation figures Yahoo sets a session cookie that the app keeps only in memory and discards when it closes)
- **Frankfurter (ECB)** and **Open ExchangeRate-API** (exchange rates)
- **alternative.me** (Crypto Fear & Greed Index and its history)
- **TEFAS** (`www.tefas.gov.tr`, Turkish investment fund prices) and **BtcTurk** public ticker (Turkey price premium)
- **GitHub** (`raw.githubusercontent.com`, the monthly CPI data file published in this repository) and **Yahoo Finance** daily USD/TRY and gold closes for the real-return analysis
- Only if you connect them in Real Portfolio: the **Binance, BtcTurk, OKX, Bybit** and **Kraken** account APIs, called with your own read-only key, and the public blockchain services for addresses you watch (see section 3)
- Logo and flag images from **CoinCap, jsDelivr, Binance static assets, Financial Modeling Prep, Parqet** and **flagcdn**

All connections use HTTPS; connections to Binance spot, Yahoo Finance, Frankfurter and Open ExchangeRate-API additionally use SPKI SHA-256 certificate pinning.

### 10. Children's Privacy & Financial Disclaimer
Coin Moino is not directed to children under the age of 13, and account creation is blocked for users under 13. All displayed market data and simulated wallet calculations are strictly informational and do **not** constitute investment advice, brokerage, or custody.

### 11. Changes to This Policy
We will update this page and the "Last Updated" date when our practices change. Significant changes will also be announced in the app's release notes.

### 12. Contact
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Email:** pandadombik@gmail.com
- **Support:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
