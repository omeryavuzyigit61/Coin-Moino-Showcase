# Coin Moino — Gizlilik Politikası (Türkçe)

**Son Güncelleme:** 2026-12-02  
**Uygulama:** Coin Moino (`com.coinmoino.app`)  
**Platformlar:** Android & iOS (Kotlin Multiplatform)  
**Veri Sorumlusu / Geliştiriciler:** Ömer Yavuzyiğit & Ertuğrul Koç — pandadombik@gmail.com  
**English Version:** [PRIVACY_POLICY](PRIVACY_POLICY)

---

### 1. Misafir Modu ve İsteğe Bağlı Üyelik
Coin Moino **misafir öncelikli** tasarlanmıştır: hiçbir hesap açmadan canlı kripto, borsa (BIST / ABD / Dünya / ETF / Endeks / Emtia) ve döviz piyasalarını takip edebilir, çoklu cüzdan simülasyonu ve tüm portföy analizlerini cihazınızda kullanabilirsiniz.
- Misafir modunda tarafımızca hiçbir kişisel veri toplanmaz veya herhangi bir sunucuda saklanmaz; tüm verileriniz cihazınızda şifreli olarak kalır.
- Misafir modunda da hesapla kullanımda da reklam kimliği (`AD_ID`), reklam SDK'sı, analitik SDK'sı, hata raporlama SDK'sı veya üçüncü taraf izleme aracı kullanılmaz.

### 2. Yerel Şifreli Depolama
Cüzdanlarınız, nakit bakiyeleriniz, işlem defteriniz, sanal limit emirleriniz, fiyat alarmlarınız ve isteğe bağlı PIN özetiniz (`PBKDF2-HMAC-SHA256`) cihazınızda donanım destekli şifreleme ile saklanır:
- **Android:** Android Hardware Keystore destekli Google Tink AES-256-GCM ve SQLCipher AES-256 Room veritabanı (`android:allowBackup="false"`).
- **iOS:** Apple Keychain (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, iCloud senkronizasyonuna kapalı) ve `NSFileProtectionComplete` yerel veritabanı kasası.
- **Ana ekran widget'ı:** favori coinlerinizin fiyatlarını gösterir. Portföy değeriniz yalnızca *Ayarlar → Widget'ta portföy değerini göster* açıksa ve gizlilik modu kapalıyken görünür.

### 3. İsteğe Bağlı Gerçek Portföy (yalnızca bu cihazda saklanır)
Gerçek yatırımlarınızı simülasyonla karşılaştırmak için ekleyebilirsiniz. Bu özellik isteğe bağlıdır ve **yalnızca okuma** yapar: uygulama alım-satım, transfer veya para çekme yapamaz.
- **Borsa bağlantıları (Binance, BtcTurk, OKX, Bybit, Kraken):** kendi oluşturduğunuz API anahtarını (OKX için ayrıca passphrase) yapıştırırsınız. Anahtar cihazın güvenli anahtar deposunda şifreli saklanır ve yalnızca bakiyenizi (Binance ve BtcTurk'te ayrıca işlem geçmişinizi) okumak için **doğrudan ilgili borsanın resmi API'sine** (`api.binance.com`, `api.btcturk.com`, `www.okx.com` veya `tr.okx.com`, `api.bybit.com` veya `api.bybit.tr`, `api.kraken.com`) gönderilen okuma isteklerini imzalamakta kullanılır. Uygulama alım-satım veya para çekme yapabilen anahtarları kabul etmez: Binance, OKX ve Bybit'te anahtarın izinlerini okur; Kraken'de iki zararsız kontrol isteği gönderir (asla gerçekleştirilmeyen bir emir *doğrulaması* ve var olmayan bir çekim adresi için ücret sorgusu; hiçbir işlem yapılmaz, para hareket etmez). BtcTurk anahtar izinlerini göstermediğinden orada lütfen yalnızca okuma yetkili anahtar oluşturun.
- **İzlenen adresler (Bitcoin, Ethereum):** bakiyesini görmek için herkese açık bir alma adresi yapıştırabilirsiniz. Özel anahtar veya kurtarma kelimeleri asla istenmez. Adres cihazda şifreli saklanır ve yalnızca bakiyesini okumak için herkese açık blokzincir hizmetlerine gönderilir: Bitcoin için `mempool.space` (yedek `blockstream.info`), Ethereum için herkese açık Ethereum düğümleri `ethereum-rpc.publicnode.com` (yedek `eth.drpc.org`; ETH ile birlikte USDT, USDC, DAI ve WBTC). Her web sitesinde olduğu gibi bu hizmetler sorgulanan adresi ve IP adresinizi görebilir.
- **CSV içe aktarma ve elle girişler:** içe aktardığınız veya yazdığınız işlem kayıtları.
- **Nerede saklanır:** bakiyeler, işlemler, anahtarlar ve izlenen adresler şifreli yerel veritabanında/anahtar deposunda kalır. **Coin Moino sunucularına asla gönderilmez ve bulut yedeğine dahil edilmez.**
- **Silme:** Gerçek Portföy ekranında hesabı kaldırdığınızda anahtarı ve kayıtları silinir; uygulamayı kaldırmak her şeyi siler.
- Bu varlıkları değerlemek ve reel (enflasyondan arındırılmış) getiriyi hesaplamak için uygulama halka açık fiyatları okur (bkz. bölüm 9). Bu isteklerle kişisel veri gönderilmez.

### 4. İsteğe Bağlı Hesap ve Bulut Yedekleme (Google Firebase)
Yalnızca kendi tercihinizle portföyünüzü buluta yedeklemek ve başka cihazlardan erişmek için **Google**, **Apple** (iOS) veya **E-posta & Şifre** ile giriş yaparsanız aşağıdaki veriler işlenir:

| Veri | Amaç | Zorunlu mu? |
|---|---|---|
| E-posta adresi | Giriş, şifre sıfırlama, hesabın tanınması | Evet |
| Firebase kullanıcı kimliği (UID) | Profil ve yedeğin hesabınıza bağlanması | Evet |
| Kullanıcı adı | Benzersiz hesap adı | Evet |
| Doğum tarihi | 13 yaş ve üzeri olduğunuzun doğrulanması | Evet |
| Cinsiyet | İsteğe bağlı profil alanı (varsayılan: "Belirtmek İstemiyorum") | Hayır |
| Ad ve profil fotoğrafı bağlantısı (yalnızca Google ile giriş) | Google tarafından Firebase Authentication kaydına otomatik eklenir | Yalnızca Google ile girişte |
| Ad ve e-posta adresi (Apple ile giriş, yalnızca iOS) | İlk girişte Apple tarafından iletilir; Apple'ın "E-postamı Gizle" yönlendirme adresini seçebilirsiniz | Yalnızca Apple ile girişte |
| Portföy yedeği (sanal cüzdanlar, nakit bakiyeleri, işlem defteri, günlük özetler, sanal limit emirleri) | Bulut yedekleme ve cihazlar arası senkronizasyon | Yedekleme yaptığınızda |

- **Cihazlarınız arasında canlı senkron:** giriş yaptıysanız ve uygulama açıksa, uygulama yedeğin son değişiklik zamanını yaklaşık 90 saniyede bir ve uygulamaya her döndüğünüzde kontrol eder; başka bir cihazınız değiştirdiyse yeni sürümü indirir. İki cihaz farklı verileri değiştirdiyse hiçbir şeyin üzerine yazılmaz: senkron durur ve hangi sürümü tutacağınızı siz seçersiniz. Bunun için arka planda hiçbir şey çalışmaz.
- **Hizmet sağlayıcı:** Veriler, veri işleyen sıfatıyla **Google Firebase** tarafından işlenir. Profil ve portföy verileri **Cloud Firestore, `europe-west3` (Frankfurt)** bölgesinde saklanır. Giriş bilgileri, Google'ın küresel altyapısında çalışan **Firebase Authentication** tarafından yönetilir (bu altyapı AB ve Türkiye dışındaki sunucuları içerebilir; bu kapsamda yurt dışına veri aktarımı gerçekleşebilir). Google, kötüye kullanımı önlemek amacıyla giriş sırasında IP adresi gibi teknik bilgileri işleyebilir. Ayrıntılar: [Firebase Gizlilik ve Güvenlik](https://firebase.google.com/support/privacy).
- **Güvenlik:** Tüm trafik aktarım sırasında HTTPS/TLS ile şifrelenir; Firestore Güvenlik Kuralları sayesinde kayıtlarınızı yalnızca kendi hesabınız okuyup yazabilir (yayınladığınız lig kayıtlarını herkes okuyabilir ancak yalnızca siz değiştirebilirsiniz).
- **Satış veya reklam yoktur:** Verileriniz asla satılmaz, kiralanmaz veya reklam amaçlı kullanılmaz. Kendi isteğinizle yayınladığınız anonim lig skoru dışında hiçbir veriniz başka kullanıcılara gösterilmez (bkz. bölüm 5).
- **13 yaş altı:** Yaş kontrolünde kullanıcının 13 yaşından küçük olduğu anlaşılırsa hesap ve ilgili tüm bulut verileri anında silinir.

### 5. İsteğe Bağlı Aylık Lig (herkese açık, anonim)
Aylık Lig isteğe bağlıdır ve ayrı bir sanal cüzdan kullanır. Veriler **yalnızca giriş yapmışken "Skorumu Lige Yayınla"ya dokunduğunuzda** yayınlanır.
- **Yayınlananlar:** hesap kimliğinizden türetilen anonim takma ad (örn. `#4F2A9C`), kaydın teknik kimliği olarak Firebase kullanıcı kimliğiniz (UID), ay, sanal getiri yüzdeniz, işlem sayınız ve başarı oranınız.
- **Asla yayınlanmayanlar:** kullanıcı adınız, e-posta adresiniz, doğum tarihiniz, cinsiyetiniz ve portföy ayrıntılarınız.
- **Kimler görebilir:** uygulamayı kullanan herkes (hesabı olmayanlar dahil).
- **Kaldırma:** Hesabınızı sildiğinizde tüm aylara ait lig kayıtlarınız silinir; `pandadombik@gmail.com` adresinden de kaldırılmasını isteyebilirsiniz.
- Lig sonuçları simülasyondur, ödül içermez ve yatırım tavsiyesi değildir.

### 6. Saklama Süresi
- Hesap ve yedek verileri **yalnızca hesabınız açık olduğu sürece** saklanır.
- Hesabınızı sildiğinizde profiliniz, kullanıcı adınız, lig kayıtlarınız ve bulut yedekleriniz Cloud Firestore'dan anında silinir ve Firebase Authentication hesabınız kaldırılır. Google altyapısındaki yedek kopyalar Google'ın standart silme süreleri içinde temizlenir.
- Cihazınızdaki yerel veriler, siz silene veya uygulamayı kaldırana kadar cihazınızda kalır.

### 7. Hesap ve Verileri Silme
Hesabınızı ve tüm lig kayıtlarınız dahil ilgili bütün bulut verilerinizi dilediğiniz an kalıcı olarak silebilirsiniz:
- **Uygulama içinden:** Ayarlar → Hesap & Bulut Yedekleme → Hesabımı Kalıcı Olarak Sil
- **Uygulama olmadan:** [Hesap Silme sayfasındaki](ACCOUNT_DELETION) adımları izleyin veya kayıtlı e-posta adresinizden `pandadombik@gmail.com` adresine yazın. Talepler en geç **30 gün** içinde tamamlanır.

### 8. Haklarınız (KVKK ve GDPR)
6698 sayılı KVKK'nın 11. maddesi ve GDPR kapsamında kişisel verilerinizin işlenip işlenmediğini öğrenme, bilgi talep etme, düzeltilmesini veya silinmesini isteme, işlemeye itiraz etme ve Kişisel Verileri Koruma Kurulu'na şikâyette bulunma haklarına sahipsiniz. Hesap verilerinin işlenmesinin hukuki dayanağı, talep ettiğiniz isteğe bağlı yedekleme hizmetinin sunulması (sözleşmenin ifası) ve gerektiğinde açık rızanızdır. Haklarınızı kullanmak için `pandadombik@gmail.com` adresine yazabilirsiniz.

### 9. Piyasa Veri Sağlayıcıları ve Ağ Güvenliği
Uygulama halka açık piyasa verilerini doğrudan aşağıdaki sağlayıcılardan alır. Bu sağlayıcılara kişisel veri gönderilmez (bölüm 3'te anlatılan, kendi kurduğunuz okuma amaçlı borsa istekleri hariç); her internet isteğinde olduğu gibi IP adresinizi görebilirler.
- **Binance** (spot fiyatlar, grafikler, emir defteri; vadeli işlem fonlama oranı ve açık pozisyon) ve **Yahoo Finance** (hisse fiyatları, grafikler, temettüler, F/K ve PD/DD gibi değerleme verileri; değerleme verileri için Yahoo bir oturum çerezi verir, uygulama bunu yalnızca bellekte tutar ve kapanınca siler)
- **Frankfurter (ECB)** ve **Open ExchangeRate-API** (döviz kurları)
- **alternative.me** (Kripto Korku & Açgözlülük Endeksi ve geçmişi)
- **TEFAS** (`www.tefas.gov.tr`, yatırım fonu fiyatları) ve **BtcTurk** halka açık fiyatları (Türkiye fiyat farkı)
- **GitHub** (`raw.githubusercontent.com`, bu depoda yayımlanan aylık TÜFE veri dosyası) ve reel getiri analizi için **Yahoo Finance** günlük dolar/TL ve altın kapanışları
- Yalnızca Gerçek Portföy'de bağlarsanız: kendi okuma yetkili anahtarınızla **Binance, BtcTurk, OKX, Bybit** ve **Kraken** hesap API'leri ile izlediğiniz adresler için herkese açık blokzincir hizmetleri (bkz. bölüm 3)
- **CoinCap, jsDelivr, Binance statik dosyaları, Financial Modeling Prep, Parqet** ve **flagcdn** üzerinden logo ve bayrak görselleri

Tüm bağlantılar HTTPS kullanır; Binance spot, Yahoo Finance, Frankfurter ve Open ExchangeRate-API bağlantılarında ayrıca SPKI SHA-256 sertifika sabitleme uygulanır.

### 10. Çocukların Gizliliği ve Yasal Uyarı
Coin Moino 13 yaşından küçük çocuklara yönelik değildir ve 13 yaş altı kullanıcıların hesap oluşturması engellenir. Uygulamadaki tüm piyasa verileri ve cüzdan simülasyonları yalnızca bilgilendirme amaçlıdır; alım-satım aracılığı, saklama hizmeti veya yatırım tavsiyesi değildir.

### 11. Politika Değişiklikleri
Uygulamalarımız değiştiğinde bu sayfayı ve "Son Güncelleme" tarihini güncelleriz. Önemli değişiklikler uygulamanın sürüm notlarında da duyurulur.

### 12. İletişim
- **Geliştiriciler:** Ömer Yavuzyiğit & Ertuğrul Koç
- **E-posta:** pandadombik@gmail.com
- **Destek:** https://github.com/omeryavuzyigit61/Coin-Moino-Showcase/issues
