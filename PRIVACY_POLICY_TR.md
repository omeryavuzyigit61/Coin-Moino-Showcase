# Coin Moino — Gizlilik Politikası (Google Play & Apple App Store)

**Uygulama:** Coin Moino (`com.coinmoino.app`)  
**Yürürlük Tarihi:** 30 Kasım 2026  
**İletişim:** `yavuzyigitomer52@gmail.com`

---

## 1. Sıfır Kişisel Veri Toplama
**Coin Moino** hiçbir kişisel veri, kimlik bilgisi, e-posta adresi, konum bilgisi, cihaz tanımlayıcısı, analitik telemetri veya reklam kimliği (`AD_ID`) **toplamaz, saklamaz veya üçüncü taraflarla paylaşmaz**. Uygulama içerisinde kullanıcı hesabı oluşturma zorunluluğu ve reklam ağı SDK'sı bulunmaz.

## 2. Yerel Şifreli Depolama
Portföy işlemleriniz, fiyat alarmlarınız, favori listeniz ve PIN özetiniz (`PBKDF2-HMAC-SHA256`) yalnızca cihazınızda donanım destekli şifreleme ile saklanır:

- **Android:** Android Keystore + Google Tink `AES-256-GCM` ve `SQLCipher AES-256` şifreli yerel veritabanı (`allowBackup="false"`).
- **iOS:** Apple Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, iCloud yedeğine kapalı) ve `NSFileProtectionComplete` yerel dosya koruması.

Kişisel portföy verileriniz hiçbir zaman uzak bir sunucuya veya buluta gönderilmez.

## 3. Halka Açık Piyasa Verileri ve SSL Sertifika Sabitleme
Canlı kripto, borsa (BIST 100, ABD, Küresel Endeksler, Emtialar) ve döviz verileri yalnızca halka açık piyasa uç noktalarından (`data-api.binance.vision`, `stream.binance.com`, `query1.finance.yahoo.com`, `api.frankfurter.dev`, `open.er-api.com`) **TLS 1.3 + SPKI SHA-256 Sertifika Sabitleme** (Android OkHttp + iOS Darwin) ile okunur. Varlık logoları ve ülke bayrakları halka açık HTTPS CDN kaynaklarından yüklenir.

## 4. Biyometrik Doğrulama ve Bildirimler
- **Biyometri (Parmak İzi / Face ID):** Doğrulama yalnızca işletim sistemi tarafından yerel olarak gerçekleştirilir (`BiometricPrompt` / `LAContext`); biyometrik veriler uygulama tarafından erişilemez.
- **Bildirimler:** Bildirim izni yalnızca kullanıcının kendi belirlediği fiyat alarmları tetiklendiğinde yerel bildirim göstermek için kullanılır.

## 5. Sorumluluk Reddi (Yatırım Tavsiyesi Değildir)
Coin Moino yalnızca bilgilendirme ve kişisel yerel portföy takibi amaçlı bir piyasa veri terminalidir. Alım-satım aracılığı, saklama hizmeti veya yatırım tavsiyesi sunmaz.

---

[English Version (Privacy Policy)](PRIVACY_POLICY)
