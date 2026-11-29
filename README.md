<p align="center">
  <img src="docs/icon.png" width="96" alt="Coin Moino — Eclipse Coin App Icon"/>
</p>

# Coin Moino — Cross-Platform Crypto, Stocks (BIST & Global), Forex & Encrypted Portfolio Terminal (Android & iOS)

<p align="center">
  <strong>Kotlin Multiplatform (KMP) • Compose Multiplatform (Android & iOS) • Live WebSockets • BIST 100 & Global Stocks • 160+ World Currencies • Technical Analysis Engine • Encrypted Local Vault • Zero Tracking</strong>
</p>

**Coin Moino** (`com.coinmoino.app` — **v3.2.0**) is a privacy-first cross-platform financial terminal for **Android and iOS**. It delivers live cryptocurrency markets, **BIST 100 + US Equities + Global Indices + Commodities**, interactive 60 FPS candlestick & area charts with live **EMA (20/50)** overlays, **RSI (14)**, **Bollinger Bands**, **Support & Resistance Pivot Levels**, real-time order books, 160+ world currencies with inline 30-day sparklines & cross-rates, a unified crypto+fiat converter, encrypted DCA/PnL portfolio analytics, and background price alerts — **with zero user accounts and zero personal data collection**.

> **Note:** This public repository hosts the product showcase, live in-app screenshots, release notes, and official Google Play & Apple App Store Privacy Policy. The application source code is maintained privately.

---

## Live In-App Screenshots (Obsidian Terminal — v3.2.0)

<table>
  <tr>
    <td align="center"><strong>Live Crypto Markets</strong></td>
    <td align="center"><strong>Borsa (BIST, US, Indices & Gold)</strong></td>
    <td align="center"><strong>Forex (Inline 30D Sparklines)</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/01_markets.png" width="260" alt="Live Crypto Markets"/></td>
    <td><img src="docs/screenshots/08_stocks_bist.png" width="260" alt="Borsa BIST and Global Stocks"/></td>
    <td><img src="docs/screenshots/03_currency_rates.png" width="260" alt="Forex Rates with Inline Sparklines"/></td>
  </tr>
  <tr>
    <td align="center"><strong>Crypto Detail (Analysis, RSI & Pivots)</strong></td>
    <td align="center"><strong>Stock Detail (Ranges, RSI & Pivots)</strong></td>
    <td align="center"><strong>Forex Detail (Technicals & Cross-Rates)</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/02_coin_detail_chart.png" width="260" alt="Crypto Detail Analysis and Pivots"/></td>
    <td><img src="docs/screenshots/10_stock_detail.png" width="260" alt="Stock Detail Ranges, Technicals and Pivots"/></td>
    <td><img src="docs/screenshots/09_currency_detail.png" width="260" alt="Forex Detail Technicals and Cross-Rates"/></td>
  </tr>
  <tr>
    <td align="center"><strong>Crypto + BIST Encrypted Portfolio</strong></td>
    <td align="center"><strong>Unified Crypto + Fiat Converter</strong></td>
    <td align="center"><strong>Price Alerts & Security (v3.2.0)</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05_portfolio_analytics.png" width="260" alt="Crypto and BIST Portfolio Analytics"/></td>
    <td><img src="docs/screenshots/04_unified_converter.png" width="260" alt="Unified Converter"/></td>
    <td>
      <img src="docs/screenshots/06_price_alerts.png" width="128" alt="Price Alerts"/>
      <img src="docs/screenshots/07_settings_security.png" width="128" alt="Coin Moino KMP Security Settings v3.2.0"/>
    </td>
  </tr>
</table>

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
| **Store Compliance** | Zero tracking, zero analytics, `AD_ID` permission removed | Zero tracking, zero data collected (`PrivacyInfo.xcprivacy` bundled) |

---

## Privacy Policy (Google Play & Apple App Store)

- Full bilingual Privacy Policy (English & Türkçe): **[PRIVACY_POLICY.md](PRIVACY_POLICY.md)**
- Web URL (GitHub Pages): **https://omeryavuzyigit61.github.io/Coin-Moino-Showcase/PRIVACY_POLICY**

---

## Support & Feedback

- **Issues / Feature Requests:** [GitHub Issues](https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues)
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Contact:** yavuzyigitomer52@gmail.com
