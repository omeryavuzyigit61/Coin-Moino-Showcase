# Coin Moino — Gizlilik Politikası (Türkçe)

**Son Güncelleme:** 2026-11-30  
**Uygulama:** Coin Moino (`com.coinmoino.app`)  
**Platformlar:** Android & iOS (Kotlin Multiplatform)  
**English Version:** [PRIVACY_POLICY](PRIVACY_POLICY)

---

### 1. Misafir Modu ve İsteğe Bağlı Üyelik
Coin Moino **misafir öncelikli** tasarlanmıştır: hiçbir hesap açmadan canlı kripto, borsa (BIST / ABD / Dünya / ETF / Endeks / Emtia) ve döviz piyasalarını takip edebilir, çoklu cüzdan simülasyonu ve tüm portföy analizlerini cihazınızda kullanabilirsiniz.
- Misafir modunda hiçbir kişisel veri toplanmaz ve uzak sunuculara gönderilmez.
- Reklam kimliği (`AD_ID`), reklam SDK'sı veya üçüncü taraf davranışsal izleme aracı kullanılmaz.

### 2. Yerel Şifreli Depolama
Cüzdanlarınız, nakit bakiyeleriniz, işlem defteriniz, sanal limit emirleriniz, fiyat alarmlarınız ve isteğe bağlı PIN özetiniz (`PBKDF2-HMAC-SHA256`) cihazınızda donanım destekli şifreleme ile saklanır:
- **Android:** Android Hardware Keystore destekli Google Tink AES-256-GCM ve SQLCipher AES-256 Room veritabanı (`android:allowBackup="false"`).
- **iOS:** Apple Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, iCloud senkronizasyonuna kapalı) ve `NSFileProtectionComplete` yerel veritabanı kasası.

### 3. İsteğe Bağlı Bulut Yedekleme ve Giriş (Google Firebase)
Yalnızca kendi tercihinizle portföyünüzü buluta yedeklemek ve başka cihazlardan erişmek için **Google** veya **E-posta & Şifre** ile giriş yaparsanız:
- **Saklanan Hesap Bilgileri:** E-posta adresi, seçtiğiniz benzersiz kullanıcı adı, doğum tarihi (13+ yaş doğrulaması için), cinsiyet seçimi ("Belirtmek İstemiyorum" seçeneği mevcuttur) ve giriş sağlayıcısı (`Google` veya `E-posta`).
- **Saklanan Portföy Yedeği:** Sanal cüzdanlarınız, nakit bakiyeleriniz, işlem defteriniz, günlük büyüme özetleriniz ve sanal limit emirleriniz.
- **Altyapı ve Güvenlik:** Verileriniz yalnızca **Google Firebase (Authentication & Cloud Firestore, Avrupa / Frankfurt `europe-west3` bölgesi)** üzerinde TLS 1.3 ile şifrelenerek ve katı kullanıcı bazlı güvenlik kurallarıyla (yalnızca kendi `UID`'niz erişebilir) saklanır.
- **Satış veya Reklam Yoktur:** Verileriniz asla satılmaz, kiralanmaz, reklam amaçlı kullanılmaz veya başka kullanıcılarla paylaşılmaz.

### 4. Hesap ve Verileri Kalıcı Olarak Silme Hakkı
Hesap oluşturduysanız, dilediğiniz an uygulama içinden tek dokunuşla hesabınızı, profil bilgilerinizi, kullanıcı adı kaydınızı ve tüm bulut portföy yedeklerinizi kalıcı olarak silebilirsiniz:
- **Ayarlar → Hesap & Bulut Yedekleme → Hesabımı Kalıcı Olarak Sil**
- Dilerseniz `yavuzyigitomer52@gmail.com` adresinden de veri silme talebinde bulunabilirsiniz.

### 5. Piyasa Veri Kaynakları ve SSL Sabitleme
Canlı piyasa verileri yalnızca halka açık Binance, Yahoo Finance, Frankfurter ECB ve Open ExchangeRate-API uç noktalarından TLS 1.3 + SPKI SHA-256 Sertifika Sabitleme ile alınır. Piyasa veri sunucularına kişisel veri gönderilmez.

### 6. Çocukların Gizliliği ve Yasal Uyarı
Coin Moino 13 yaşından küçük çocuklara yönelik değildir. Uygulamadaki tüm piyasa verileri ve cüzdan simülasyonları yalnızca bilgilendirme amaçlıdır; alım-satım aracılığı, saklama hizmeti veya yatırım tavsiyesi değildir.

### 7. İletişim
- **Geliştiriciler:** Ömer Yavuzyiğit & Ertuğrul Koç
- **E-posta:** yavuzyigitomer52@gmail.com
- **Destek:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
