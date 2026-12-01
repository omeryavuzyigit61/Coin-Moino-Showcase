<p align="center">
  <img src="docs/icon.png" width="96" alt="Coin Moino — Eclipse Coin App Icon"/>
</p>

# Coin Moino — Cross-Platform Crypto, Stocks (BIST & Global), Forex & Encrypted Portfolio Terminal (Android & iOS)

<p align="center">
  <strong>Kotlin Multiplatform (KMP) • Compose Multiplatform (Android & iOS) • Live WebSockets • BIST 100 & Global Stocks • 160+ World Currencies • Technical Analysis Engine • Encrypted Local Vault • Guest-First • Zero Tracking</strong>
</p>

**Coin Moino** (`com.coinmoino.app`) is a privacy-first cross-platform financial terminal for **Android and iOS**. It delivers live cryptocurrency markets, **BIST 100 + US Equities + Global Indices + Commodities**, interactive 60 FPS candlestick & area charts with live **EMA (20/50)** overlays, **RSI (14)**, **Bollinger Bands**, **Support & Resistance Pivot Levels**, real-time order books, 160+ world currencies with inline 30-day sparklines & cross-rates, a unified crypto+fiat converter, encrypted DCA/PnL portfolio analytics, and background price alerts — **guest-first: every feature works without an account**. An optional Google / Email sign-in (Google Firebase) only exists to back up and sync your simulated portfolio across devices.

> **Note:** This public repository hosts the product showcase, live in-app screenshots, release notes, and official Google Play & Apple App Store Privacy Policy. The application source code is maintained privately.

---

## Live In-App Screenshots — Android & iOS (v1.4.3)

Every screen is built once with **Compose Multiplatform** and shipped natively on both platforms. Each row shows the same screen on **Android** (left) and **iOS** (right).

<p align="center">
  <a href="#-live-markets">Live Markets</a> ·
  <a href="#-detail-terminals--technical-analysis">Detail Terminals</a> ·
  <a href="#-pro-trading--analytics-new">Pro Trading &amp; Analytics</a> ·
  <a href="#-portfolio--tools">Portfolio &amp; Tools</a> ·
  <a href="#-alerts--security">Alerts &amp; Security</a>
</p>

### 📈 Live Markets

<table>
  <tr>
    <th align="left">Screen</th>
    <th align="center">🤖 Android</th>
    <th align="center">🍏 iOS</th>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Crypto Markets &amp; Fear &amp; Greed</strong><br/>
      <sub>Live WebSocket prices, Crypto Fear &amp; Greed Index (0–100 + 7D trend), Market Heatmap button, Market Pulse strip &amp; quote filters</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/01_markets.png" width="240" alt="Live Crypto Markets and Fear and Greed — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/01_markets.png" width="240" alt="Live Crypto Markets — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Stocks — Borsa (BIST &amp; Global)</strong><br/>
      <sub>BIST 100 / 30 leaders, US equities, global indices, commodities, live WebSocket &amp; Market Heatmap</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/08_stocks_bist.png" width="240" alt="Borsa BIST and Global Stocks — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/08_stocks_bist.png" width="240" alt="Borsa BIST and Global Stocks — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Forex &amp; Precious Metals</strong><br/>
      <sub>160+ world currencies, Gold (Gram, Quarter, Half, Full, Ons) &amp; Silver with 30-day sparklines and source badges</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/03_currency_rates.png" width="240" alt="Forex Rates and Precious Metals — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/03_currency_rates.png" width="240" alt="Forex Rates with Inline Sparklines — iOS"/></td>
  </tr>
</table>

### 🔬 Detail Terminals & Technical Analysis

<table>
  <tr>
    <th align="left">Screen</th>
    <th align="center">🤖 Android</th>
    <th align="center">🍏 iOS</th>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Crypto Detail &amp; Funding Rate</strong><br/>
      <sub>Chart with B/S markers &amp; Avg Cost line, live Binance Futures Perpetual Funding Rate, 24h range, book pressure &amp; technicals</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/02_coin_detail_chart.png" width="240" alt="Crypto Detail with Funding Rate and Chart — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/02_coin_detail_chart.png" width="240" alt="Crypto Detail Analysis and Pivots — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Stock Detail &amp; Real Dividends</strong><br/>
      <sub>Yahoo Finance real dividend history &amp; TTM yield, 1-tap dividend crediting, day/52W ranges, technicals &amp; position card</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/10_stock_detail.png" width="240" alt="Stock Detail with Real Yahoo Finance Dividends — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/10_stock_detail.png" width="240" alt="Stock Detail Ranges, Technicals and Pivots — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Forex &amp; Metal Detail</strong><br/>
      <sub>Technical summary, support &amp; resistance pivots, live cross-rates &amp; direct Gold/Silver portfolio trading</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/09_currency_detail.png" width="240" alt="Forex Detail Technicals and Cross-Rates — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/09_currency_detail.png" width="240" alt="Forex Detail Technicals and Cross-Rates — iOS"/></td>
  </tr>
</table>

### ⚡ Pro Trading & Analytics (New)

<table>
  <tr>
    <td align="center"><strong>Interactive Market Heatmap</strong></td>
    <td align="center"><strong>Realistic VWAP Slippage &amp; OCO / Trailing Stop</strong></td>
    <td align="center"><strong>DCA Time Machine (Real Candles)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/11_market_heatmap.png" width="240" alt="Interactive Live Market Heatmap"/></td>
    <td align="center"><img src="docs/screenshots/12_pro_trade_orders.png" width="240" alt="Realistic VWAP Slippage and Pro Orders"/></td>
    <td align="center"><img src="docs/screenshots/13_dca_backtest.png" width="240" alt="Real Historical DCA Backtest Time Machine"/></td>
  </tr>
</table>

### 💼 Portfolio & Tools

<table>
  <tr>
    <th align="left">Screen</th>
    <th align="center">🤖 Android</th>
    <th align="center">🍏 iOS</th>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Portfolio Simulator &amp; Pro Analytics</strong><br/>
      <sub>Multi-wallet simulator, Realistic Execution Mode, DCA Time Machine, Monthly League, 90D Correlation Matrix, FX vs. Asset Impact, Deep Journal &amp; PnL Share Card</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/05_portfolio_analytics.png" width="240" alt="Portfolio Simulator and Pro Analytics — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/05_portfolio_analytics.png" width="240" alt="Crypto and BIST Portfolio Analytics — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Unified Converter</strong><br/>
      <sub>High-precision crypto ↔ fiat conversion with quick amount presets</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/04_unified_converter.png" width="240" alt="Unified Converter — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/04_unified_converter.png" width="240" alt="Unified Converter — iOS"/></td>
  </tr>
</table>

### 🔔 Alerts & Security

<table>
  <tr>
    <th align="left">Screen</th>
    <th align="center">🤖 Android</th>
    <th align="center">🍏 iOS</th>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Price Alerts</strong><br/>
      <sub>Background price alerts with per-alert toggle (WorkManager on Android, BGAppRefreshTask on iOS)</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/06_price_alerts.png" width="240" alt="Price Alerts — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/06_price_alerts.png" width="240" alt="Price Alerts — iOS"/></td>
  </tr>
  <tr>
    <td width="28%" valign="middle">
      <strong>Settings & Security</strong><br/>
      <sub>Themes, colorblind mode, TR / EN language, screen protection, biometric & PIN vault lock</sub>
    </td>
    <td width="36%" align="center"><img src="docs/screenshots/07_settings_security.png" width="240" alt="Coin Moino Security Settings v3.2.0 — Android"/></td>
    <td width="36%" align="center"><img src="docs/screenshots/ios/07_settings_security.png" width="240" alt="Coin Moino Security Settings v3.2.0 — iOS"/></td>
  </tr>
</table>

<sub>iOS screenshots: iPhone 16 Pro (iOS 18.6). Prices and indicators are live market data captured at screenshot time.</sub>

---

## Core Capabilities (Android & iOS)

- **On-Device Technical Analysis Engine:**
  - Shared across Crypto, Stocks (Borsa), and Forex detail terminals: **RSI (14)** gradient gauge, **EMA (20) & EMA (50)** live chart overlays, **Bollinger Bands (20, 2σ)**, **Support & Resistance Pivot Ladder (`S2 · S1 · P · R1 · R2`)**, **Volatility %**, **Max Drawdown %**, **Bullish Candle %**, composite signal (`STRONG BUY` – `STRONG SELL`), and visual **Price Range Bars**.
- **Real-Time Crypto Terminal:**
  - Live `<50ms` WebSocket streaming (`ALL`, `FAVORITES`, `USDT`, `BTC`, `ETH`, `BNB`, `TRY`), Market Pulse strip, 60 FPS Candlestick ↔ Area Line charts (`1m` – `1M`), live Order Book with Bid/Ask pressure gauge, live Trade History, and encrypted Position card.
- **Stocks / Borsa Terminal (BIST & Global):**
  - **BIST 100 / BIST 30 Leaders** (`XU100`, `THYAO`, `ASELS`, `GARAN`, `AKBNK`, `KCHOL`, `TUPRS`, `BIMAS`, `EREGL`, `FROTO`, `TCELL`...), **US Equities** (`AAPL`, `NVDA`, `TSLA`, `MSFT`, `AMZN`, `GOOGL`, `META`, `AMD`, `NFLX`, `JPM`), **Global Indices** (`S&P 500`, `NASDAQ`, `DOW 30`, `DAX 40`), and **Commodities** (`Gold`, `Silver`, `WTI`, `Brent`).
  - Inline sparklines directly on the list + Stock Detail with `1D` – `5Y` charts, Day & 52-Week Range bars, Exchange/Session metrics, Technicals, Pivots, and direct **Add to Encrypted Portfolio**.
- **Forex & Unified Crypto+Fiat Converter:**
  - 160+ world currencies with inline 30-day trend sparklines, full Forex Detail terminal (`1D` – `5Y`) with **Live Cross-Rates & Crypto Equivalents (`TRY / USD / EUR / GBP / CHF / JPY / AED / BTC / ETH`)**, Quick Calculator, and a high-precision unified Crypto ↔ Fiat Converter.
- **Encrypted Portfolio Analytics & Background Price Alerts:**
  - Exact `BigDecimal` DCA average cost, Unrealized PnL, and ROI % across both Crypto and BIST/US Stock holdings, switchable `USD / TRY / EUR` display, Donut Allocation chart, Privacy Mode (`••••••`), and background price alert notifications.
- **Accessibility & Localization:**
  - **Dark (Obsidian)**, **Light**, and **System** themes, **Colorblind Mode (Blue / Orange)**, and instant **Turkish (`TR`) / English (`EN`)** language switching.

---

## Security & Privacy Architecture

| Protection Layer | Android | iOS |
|---|---|---|
| **Transport Security (MITM)** | TLS 1.3 + SPKI SHA-256 Certificate Pinning (OkHttp) + cleartext traffic disabled | TLS 1.3 + SPKI SHA-256 Certificate Pinning (Darwin `URLSession`) + ATS enforced |
| **Encrypted Local Storage** | Android Hardware Keystore + Google Tink AES-256-GCM + SQLCipher AES-256 (`allowBackup=false`) | Apple Keychain (`ThisDeviceOnly`, iCloud sync disabled) + `NSFileProtectionComplete` (iCloud backup excluded) |
| **App Vault Lock & Screen Shield** | `BiometricPrompt` + salted PBKDF2-HMAC-SHA256 PIN (`CharArray` RAM wiping) + `FLAG_SECURE` | Face ID / Touch ID (`LAContext`) + salted PBKDF2-HMAC-SHA256 PIN (`CharArray` RAM wiping) + App Switcher Blur Shield |
| **Optional Cloud Account** | Firebase Auth (Google / Email) + Cloud Firestore `europe-west3`, per-UID Security Rules, in-app permanent account deletion | Same (shared KMP code) |
| **Store Compliance** | No ads, no analytics, no tracking, `AD_ID` permission removed; Data safety declares optional account data | No tracking (`PrivacyInfo.xcprivacy` declares optional account data) |

---

## Privacy Policy (Google Play & Apple App Store)

- Privacy Policy (English): **[PRIVACY_POLICY.md](PRIVACY_POLICY.md)** — https://omeryavuzyigit61.github.io/Coin-Moino-Showcase/PRIVACY_POLICY
- Gizlilik Politikası (Türkçe): **[PRIVACY_POLICY_TR.md](PRIVACY_POLICY_TR.md)** — https://omeryavuzyigit61.github.io/Coin-Moino-Showcase/PRIVACY_POLICY_TR
- Account & Data Deletion / Hesap Silme: **[ACCOUNT_DELETION.md](ACCOUNT_DELETION.md)** — https://omeryavuzyigit61.github.io/Coin-Moino-Showcase/ACCOUNT_DELETION

---

## Support & Feedback

- **Issues / Feature Requests:** [GitHub Issues](https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues)
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Contact:** pandadombik@gmail.com
