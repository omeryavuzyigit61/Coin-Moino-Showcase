# Coin Moino — Privacy Policy / Gizlilik Politikası

**Last Updated / Son Güncelleme:** 2026-11-29  
**Application / Uygulama:** Coin Moino  
**Android Application ID / iOS Bundle ID:** `com.coinmoino.app`  
**Platforms / Platformlar:** Android & iOS (Kotlin Multiplatform)  
**Official Showcase & Support:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase

---

## English — Privacy Policy (Google Play & Apple App Store Compliant)

### 1. Overview & Zero Personal Data Collection
Coin Moino is a privacy-first cross-platform cryptocurrency, stock market, forex, and portfolio tracking application for Android and iOS. We **do not collect, store on external servers, sell, rent, or share** any personally identifiable information (PII), financial account credentials, location data, contacts, device advertising identifiers, or usage telemetry.
- **No Account Required:** Coin Moino works fully without registration, login, email, or phone number.
- **No Advertising or Analytics SDKs:** On Android, `com.google.android.gms.permission.AD_ID` is explicitly removed from the manifest. On iOS, `PrivacyInfo.xcprivacy` declares `NSPrivacyTracking = false` and `NSPrivacyCollectedDataTypes = []`.

### 2. Local-Only Encrypted Storage
All user-created records — including your portfolio buy transactions, watchlist favorites, price alert targets, and app preferences — remain **exclusively on your device**:
- **Android:** Portfolio, favorites, alerts, and offline cache are stored locally in an **AES-256 encrypted SQLCipher Room database** keyed via **Google Tink AEAD + Android Hardware Keystore**. Settings and security preferences are encrypted with Google Tink AES-256-GCM (`android:allowBackup="false"`).
- **iOS:** Settings, security preferences, and PIN hashes are stored in **Apple Keychain** with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` and `kSecAttrSynchronizable = false` (explicitly excluded from iCloud Keychain sync). The local Room SQLite database is stored in a dedicated vault directory protected by **`NSFileProtectionComplete`** (hardware AES-256 encryption while locked) and excluded from iCloud/iTunes backups (`NSURLIsExcludedFromBackupKey`).
- **Screen Capture Protection:** Enabled by default on Android via `FLAG_SECURE` and on iOS via an automatic **App Switcher `UIVisualEffectView` Blur Shield** on `UIApplicationWillResignActiveNotification`.

### 3. Biometric & PIN Security
- **Biometrics:** Optional authentication uses Android's native `BiometricPrompt` and Apple's `LocalAuthentication` (`LAContext` — Face ID / Touch ID). Biometric data never leaves the OS secure enclave and is never accessed or stored by Coin Moino.
- **PIN Lock:** Optional PIN codes are salted with a cryptographically secure random salt (`SecureRandom` on Android / `SecRandomCopyBytes` on iOS), derived using **PBKDF2-HMAC-SHA256**, stored locally in encrypted storage, and wiped from RAM (`CharArray.fill('\u0000')`) immediately after processing.

### 4. Third-Party Public Market Data APIs
To display live cryptocurrency prices, stock quotes, charts, order books, trade history, and foreign exchange rates, Coin Moino makes direct, unauthenticated, **SPKI SHA-256 certificate-pinned** (`HTTPS`/`WSS`) requests to public market data services:
- **Binance Public Market Data** (`https://data-api.binance.vision`, `wss://stream.binance.com`) — public crypto quotes, candlestick history, order book, and trades.
- **Yahoo Finance Public Market Data** (`https://query1.finance.yahoo.com`) — public BIST, US equities, global indices, commodities, and FX intraday historical charts.
- **Frankfurter API** (`https://api.frankfurter.dev`) — European Central Bank (ECB) reference exchange rates and historical trends.
- **Open ExchangeRate-API** (`https://open.er-api.com`) — public foreign exchange reference rates.
- **Public Asset Icon CDNs** (`cdn.jsdelivr.net`, `assets.coincap.io`, `flagcdn.com`) — cryptocurrency and country flag icons.

No personal identifiers or portfolio holdings are ever transmitted to these endpoints.

### 5. Platform Permissions
- **Network (`INTERNET` / `ACCESS_NETWORK_STATE` / iOS ATS):** Required strictly for live public market, stock, and forex quotes.
- **Notifications (`POST_NOTIFICATIONS` on Android 13+ / `UNUserNotificationCenter` on iOS, Optional):** Used exclusively to deliver local alerts when a user-created price target is met.
- **Biometrics (`USE_BIOMETRIC` on Android / `NSFaceIDUsageDescription` on iOS, Optional):** Used exclusively when you enable Biometric Vault Lock in Settings.

### 6. Children's Privacy & Financial Disclaimer
Coin Moino is a financial market information tool and is not directed to children under the age of 13. All displayed prices, exchange rates, charts, technical indicators, and analytics are strictly informational and do **not** constitute financial or investment advice. Coin Moino never executes trades or custodies funds.

### 7. Data Deletion & User Rights
Because 100% of your data resides locally on your device, you can delete individual records inside the app or permanently erase all stored data at any time by clearing app storage or uninstalling Coin Moino.

### 8. Contact
- **Developers:** Ömer Yavuzyiğit & Ertuğrul Koç
- **Email:** yavuzyigitomer52@gmail.com
- **Support & Issues:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues

---

## Türkçe — Gizlilik Politikası (Google Play & Apple App Store Uyumlu)

### 1. Genel Bakış ve Sıfır Kişisel Veri Toplama
Coin Moino (`com.coinmoino.app`), Android ve iOS için geliştirilmiş gizlilik odaklı bir kripto para, borsa, döviz ve portföy takip uygulamasıdır. Hiçbir kişisel veriyi (ad, e-posta, telefon, konum, rehber, borsa API anahtarı veya reklam kimliği) **toplamaz, uzak sunuculara göndermez, satmaz veya üçüncü taraflarla paylaşmaz**.
- **Hesap / Giriş Yoktur:** Uygulama tamamen hesap açmadan çalışır.
- **Reklam ve İzleme SDK'sı Yoktur:** Android manifest dosyasından `AD_ID` izni kaldırılmış; iOS tarafında `PrivacyInfo.xcprivacy` ile sıfır takip ve sıfır veri toplama beyan edilmiştir.

### 2. Yalnızca Cihaz İçi Şifreli Depolama
Portföy alım kayıtlarınız, favori listeniz, fiyat alarmlarınız ve uygulama ayarlarınız **yalnızca kendi cihazınızda** tutulur:
- **Android:** Portföy, favoriler, alarmlar ve çevrimdışı önbellek; anahtarı **Android Hardware Keystore + Google Tink AEAD** ile korunan **SQLCipher AES-256** veritabanında saklanır. Ayarlar Tink AES-256-GCM ile şifrelenir (`android:allowBackup="false"`).
- **iOS:** Ayarlar, güvenlik tercihleri ve PIN özetleri `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` ve `kSecAttrSynchronizable = false` bayraklarıyla (iCloud senkronizasyonuna kapalı) **Apple Keychain** içinde saklanır. Yerel Room veritabanı **`NSFileProtectionComplete`** donanım koruması ve iCloud yedekleme hariç tutma (`NSURLIsExcludedFromBackupKey`) ile korunur.
- **Ekran Görüntüsü Koruması:** Android'de `FLAG_SECURE`, iOS'ta uygulama arka plana geçerken otomatik **Blur Shield** koruması varsayılan olarak aktiftir.

### 3. Biyometrik Kilit ve PIN Güvenliği
- Parmak izi / Face ID doğrulaması Android `BiometricPrompt` ve iOS `LAContext` işletim sistemi arayüzlerini kullanır; biyometrik verileriniz uygulamaya hiçbir zaman ulaşmaz.
- Opsiyonel PIN kilidi kriptografik rastgele tuz (salt) ile **PBKDF2-HMAC-SHA256** kullanılarak yalnızca yerel olarak özetlenir ve işlem biter bitmez RAM bellekten (`CharArray`) sıfırlanır.

### 4. Üçüncü Taraf Kamusal Piyasa API'leri
Canlı kripto fiyatları, borsa hisseleri, grafikler, emir defteri ve döviz kurları için uygulama çift motorlu **SPKI SHA-256 SSL Pinning** (Android OkHttp + iOS Darwin) korumalı `HTTPS`/`WSS` üzerinden yalnızca anahtarsız kamusal veri kaynaklarına bağlanır:
- **Binance Public Market Data** (`data-api.binance.vision`, `stream.binance.com`)
- **Yahoo Finance Public Market Data** (`query1.finance.yahoo.com`) — BIST, ABD hisseleri, küresel endeksler ve emtia verileri
- **Frankfurter ECB API** (`api.frankfurter.dev`)
- **Open ExchangeRate-API** (`open.er-api.com`)
- **İkon ve Bayrak CDN'leri** (`cdn.jsdelivr.net`, `assets.coincap.io`, `flagcdn.com`)

Bu kaynaklara portföy veriniz veya kişisel bilginiz kesinlikle iletilmez.

### 5. İzinler, Veri Silme ve Yatırım Uyarısı
- `INTERNET` / Ağ: Canlı piyasa, borsa ve döviz verilerini almak için.
- Bildirimler *(Opsiyonel)*: Yalnızca kurduğunuz fiyat alarmları tetiklendiğinde yerel bildirim göstermek için.
- Biyometri / Face ID *(Opsiyonel)*: Ayarlardan Biyometrik Kilit açıldığında cihaz içi kimlik doğrulama için.
- Tüm veriler yalnızca cihazınızda bulunduğundan uygulama verilerini temizleyerek veya uygulamayı kaldırarak tüm kayıtlarınızı kalıcı olarak silebilirsiniz. Uygulamadaki fiyatlar, teknik analiz göstergeleri ve hesaplamalar yalnızca bilgilendirme amaçlıdır, yatırım tavsiyesi niteliği taşımaz.

### 6. İletişim
- **Geliştiriciler:** Ömer Yavuzyiğit & Ertuğrul Koç
- **E-posta:** yavuzyigitomer52@gmail.com
- **Destek & Geri Bildirim:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
