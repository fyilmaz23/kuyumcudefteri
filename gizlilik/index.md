---
title: Kuyumcu Defteri – Gizlilik Politikası ve KVKK Aydınlatma Metni
lang: tr
---

# Kuyumcu Defteri – Gizlilik Politikası ve KVKK Aydınlatma Metni

Son güncelleme: 27.12.2026

Bu metin, Kuyumcu Defteri'nin Windows ve Android uygulamaları ("Uygulama") için geçerlidir. Uygulama, kuyumcuların
müşteri, altın ve döviz hesaplarını tuttuğu bir defterdir.

**Geliştiren ve dağıtan:** Fatih Yılmaz (Microsoft Store'da "Fatih Apps")
**Gizlilik ve KVKK başvuruları:** kuyumcudefteri@outlook.com

## Kısaca

- Defterinizdeki kayıtlar sizin bilgisayarınızda ve isterseniz sizin Google Drive'ınızda durur.
- Geliştiricinin sunucusu yoktur. Geliştirici müşteri kayıtlarınızı görmez, almaz, satmaz.
- Uygulamada reklam yoktur; geliştirici kullanımınızı izlemez. Uygulamanın kullandığı Google ve Microsoft bileşenleri
  kendi teknik tanılama verilerini bu şirketlere gönderebilir (aşağıda açıklanmıştır).

## 1. Defterinizdeki müşteri verileri

Uygulamaya siz (işletme) şu verileri girersiniz: müşteri adı ve telefon numarası; işlemler (tutar, cins, tarih,
açıklama, müşteriye teslim edilecekler); stok kayıtları; iş yeri adı ve ayarlar.

**Bu verilerin veri sorumlusu, 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) bakımından sizin işletmenizdir.**
Hangi müşteriyi, hangi amaçla kaydedeceğinize siz karar verirsiniz. Geliştirici bu verilere erişmez ve onları sizin
adınıza işlemez. Müşterilerinizi bilgilendirmek, taleplerini yanıtlamak, verileri korumak ve gerekiyorsa VERBİS'e
kaydolmak işletmenizin yükümlülüğüdür.

Bir kuyumcunun müşterisiyseniz ve bu Uygulamada tuttuğu kaydınızla ilgili talebiniz varsa o kuyumcuya başvurmalısınız.

### Veriler nerede durur?

- **Windows:** Bilgisayarınızda, Uygulamanın kendi klasöründe. Yerel yedekler Belgeler klasörünüze alınır; son 30 günün
  yedekleri (en az 10 yedek) saklanır.
- **Google Drive (isteğe bağlı):** Google hesabınızı bağlarsanız yedekler **sizin** Drive'ınızdaki "Kuyumcu Defteri
  Yedekleri" klasörüne yüklenir. 2.6.0'dan sonraki sürümlerde yedek, bilgisayarınızdan çıkmadan sizin belirlediğiniz yedek
  parolasıyla şifrelenir; Google içeriğini okuyamaz. Son 14 günün ve son 12 ayın yedekleri saklanır.
- **Android (salt okunur):** Drive'ınızdaki son yedek doğrudan telefona iner ve Uygulamanın özel alanında durur. Android'in
  bulut yedeğine ve cihazdan cihaza aktarıma dahil edilmez. Uygulama kaldırılınca silinir.

### Nasıl korunur?

- Google ile iletişim şifreli bağlantıyla (HTTPS) yapılır. Bilgisayardaki Google bağlantı bilgisi, Windows'un kullanıcı
  hesabınıza bağlı korumasıyla şifrelenerek saklanır.
- **Drive yedeği (2.6.0'dan sonraki sürümler):** Yedek parolanızdan türetilen anahtarla (PBKDF2, AES-256-GCM) şifrelenir. Parola
  geliştiriciye veya Google'a gönderilmez ve hiçbir yerde saklanmaz; türetilen anahtar bilgisayarınızın ve telefonunuzun güvenli
  deposunda durur. **Parolayı kaybederseniz Drive'daki yedek açılamaz; geliştirici de açamaz.** Drive'ı daha eski bir sürümde
  bağladıysanız, Ayarlar'da parola belirleyene kadar yedekler şifresiz sürer ve Uygulama sizi uyarır. Daha önce yüklenmiş şifresiz
  yedekleri aynı yerden silebilirsiniz. Dosya adları, boyutları ve yükleme zamanları ile altın fiyatı dosyası şifrelenmez.
- Bilgisayardaki defter dosyası ve yerel yedekler ile telefona inen kopya ayrıca parolayla **şifrelenmez**. Bilgisayarınızda ve telefonunuzda ekran kilidi, Google
  hesabınızda iki adımlı doğrulama kullanmanızı öneririz.

### Nasıl silinir?

- **Müşteri veya işlem silme:** Kayıt ekranlardan ve hesaplardan kaldırılır, ama veritabanı dosyasında "silindi" işaretiyle
  kalır ve daha önce alınmış yedeklerde de bulunabilir.
- **Müşteriyi kalıcı silme (Windows, 2.6.0'dan sonraki sürümler):** Müşteriyi listeden sildikten sonra Ayarlar → Kişisel Veriler bölümünde
  "Kalıcı sil" düğmesini kullanın. Müşterinin adı, telefonu ve bütün işlemleri veritabanından geri döndürülemez biçimde silinir. Stok
  ve kasa hareketlerinin miktarı ve tutarı kalır, müşteriyle bağı kesilir. Aynı bölümdeki "Eski Yedekleri Temizle" yeni bir yedek
  alır ve bilgisayardaki, bağlıysa Google Drive'daki önceki yedekleri kalıcı siler. Silme işleminin tarihi, kayıt numarası ve işlem
  sayısı (ad ve telefon olmadan) bilgisayarınızda saklanır. Ürün notlarına elle yazdığınız adları, dışa aktardığınız dosyaları ve
  başka yere kopyaladığınız yedekleri kendiniz silmelisiniz. Eski bir sürüm kullanıyorsanız kuyumcudefteri@outlook.com adresine yazın.
- **Bütün veriler:** Uygulamayı kaldırın, Uygulamanın veri klasörünü ve Belgeler'deki yedek klasörünü silin.
- **Google Drive:** "Kuyumcu Defteri Yedekleri" klasörünü silin. Uygulamaya verdiğiniz izni
  <https://myaccount.google.com/permissions> adresinden kaldırabilirsiniz.
- **Android:** Yedek sekmesindeki "Telefondan sil" ve "Bağlantıyı kes" düğmelerini kullanın ya da uygulamayı kaldırın.

## 2. Google kullanıcı verileri

Google hesabınızı bağladığınızda Uygulama yalnızca `drive.file` iznini kullanır: Drive'ınızda sadece kendi oluşturduğu
dosyaları görebilir, diğer dosyalarınıza erişemez.

- **Erişilen:** Hesabınızın e-posta adresi, Uygulamanın oluşturduğu yedekler ve güncel altın fiyatlarını içeren küçük bir dosya.
- **Kullanım amacı:** Yedeklemek, geri yüklemek, yedeği telefonda göstermek ve hangi hesabın bağlı olduğunu size göstermek.
- **Saklama:** E-posta adresi ve bağlantı bilgisi yalnızca cihazınızda durur.
- **Paylaşım:** Yoktur. Bu veriler geliştiriciye gönderilmez, reklam için veya yapay zekâ modeli eğitmek için kullanılmaz.

Uygulamanın Google API'lerinden aldığı bilgileri kullanımı, Sınırlı Kullanım (Limited Use) gereklilikleri dahil
[Google API Hizmetleri Kullanıcı Verileri Politikası](https://developers.google.com/terms/api-services-user-data-policy)'na uyar.

Google'ın sunucuları yurt dışında bulunabilir. Müşteri verilerinizi Drive'a yedeklemek işletmeniz açısından KVKK'nın
9. maddesi anlamında yurt dışına aktarım sayılabilir. Yedeğin şifreli olması bu durumu tek başına ortadan kaldırmayabilir. Drive
yedeği kapalı gelir; bağlanmadan önce Uygulama bunu size gösterir ve onayınızı ister. Açmak sizin kararınızdır.

## 3. Kamera ve yerel ağ

- **Kamera (isteğe bağlı):** Ürün etiketindeki kodu okumak için kullanılır. Görüntü yalnızca cihazınızda, o anda işlenir;
  kaydedilmez ve gönderilmez. İzin vermezseniz diğer bölümler çalışmaya devam eder.
- **Telefonla okutma (isteğe bağlı):** Telefonda okuttuğunuz ürün kodu aynı yerel ağ üzerinden bilgisayarınıza gönderilir.
  Müşteri bilgisi iletilmez.
- **TV'de Fiyat (isteğe bağlı, kapalı gelir):** Bilgisayarınız kendi ağınızda altın fiyatlarını ve iş yeri adınızı gösteren bir
  sayfa yayınlar. Aynı ağdaki cihazlar bu sayfayı açabilir. Sayfada müşteri, bakiye veya stok bilgisi yoktur.

## 4. Bağlanılan hizmetler ve teknik veriler

| Hizmet | Ne zaman | Ne gönderilir |
|---|---|---|
| Google Drive ve Google ile giriş | Siz hesabınızı bağlarsanız | 2. bölümde anlatılanlar |
| Google ML Kit (Android'de kod okuma) | Telefonda kamerayla okutma kullanılınca | Google'a tanılama ve kullanım verisi: cihaz modeli, Android sürümü, uygulama adı ve sürümü, kuruluma özel kimlik, performans ve hata bilgisi. Kamera görüntüsü ve okunan kod **gönderilmez** ([Google'ın açıklaması](https://developers.google.com/ml-kit/android-data-disclosure)) |
| Microsoft Edge WebView2 (Windows'ta ekranları gösteren bileşen) | Uygulama çalışırken | Uygulama Microsoft Defender SmartScreen içerir. SmartScreen ve WebView2, Microsoft'a güvenlik, tanılama ve çökme verisi gönderebilir. İsteğe bağlı tanılama verisini Windows Ayarları'ndaki "Tanılama ve geri bildirim" bölümünden kapatabilirsiniz ([Microsoft Gizlilik Bildirimi](https://privacy.microsoft.com/privacystatement)) |
| Elazığ Altın fiyat ekranı (elazigaltin.com/tv; Elazığ Kuyumcu Esnafları Odası) | Yalnızca Windows'ta, otomatik fiyatı seçip bilgisayarı eşleştirirseniz | Defterinizden hiçbir veri gönderilmez. Site, her web sitesi gibi IP adresinizi, tarayıcı bilgisini ve ekran boyutunu görür ve bilgisayarı eşleştirdiğiniz hesabın ekranı olarak tanır |
| Google Fonts | TV'de Fiyat sayfası açılınca | Sayfayı açan cihazın IP adresi ve tarayıcı bilgisi (yazı tipini indirmek için) |

Bu hizmetlerin kendi gizlilik politikaları geçerlidir. Google'ınki: <https://policies.google.com/privacy>.

Müşteri özeti veya fiyat görselini paylaştığınızda dosya, sizin seçtiğiniz uygulamaya (ör. WhatsApp) gider. Uygulama
kendiliğinden hiçbir şey paylaşmaz.

Windows uygulaması sorun çözmek için bilgisayarınızda bir hata günlüğü tutar. Günlük kendiliğinden gönderilmez.

## 5. KVKK aydınlatma metni: lisans ve destek için bize yazarsanız

Bu bölüm, lisans, fiyat bilgisi veya destek için geliştiriciyle iletişime geçen kişiler içindir (KVKK m. 10).

- **Veri sorumlusu:** Fatih Yılmaz, kuyumcudefteri@outlook.com
- **İşlenen veriler:** Adınız, iş yeri adınız, telefon numaranız veya e-posta adresiniz, cihaz kimliğiniz, lisans türünüz ve
  tarihleri, yazışma içeriği; satın alma olursa ödeme ve fatura bilgileri. Cihaz kimliği, bilgisayarınızdan türetilen ve
  lisansı o bilgisayara bağlayan bir koddur; Uygulama onu kendiliğinden göndermez, siz iletirsiniz.
- **Toplama yöntemi:** WhatsApp, telefon veya e-posta ile bize kendiniz iletirsiniz.

| Amaç | Hukuki sebep (KVKK m. 5/2) |
|---|---|
| Teklif vermek, lisans anahtarı üretmek ve yenilemek, destek vermek | Sözleşmenin kurulması veya ifası (c) |
| Fatura düzenlemek ve mali kayıtları saklamak | Hukuki yükümlülük (ç) |
| Lisans anlaşmazlıklarında hakkı kanıtlamak | Bir hakkın tesisi, kullanılması veya korunması (e) |

- **Aktarım:** Verileriniz satılmaz ve reklam için paylaşılmaz. Yazışmalar, kullandığınız kanala göre WhatsApp (Meta) veya
  e-posta sağlayıcısı (Microsoft) üzerinden geçer; bu şirketlerin sunucuları yurt dışında olabilir. Fatura bilgileri mali
  müşavirle ve yasal olarak yetkili kurumlarla paylaşılabilir.
- **Saklama süresi:** Lisans kayıtları lisansınız geçerli olduğu sürece; mali kayıtlar vergi mevzuatındaki saklama süresi
  boyunca tutulur. Lisansla sonuçlanmayan yazışmalar en geç 1 yıl içinde silinir.

### Haklarınız (KVKK m. 11)

Bize başvurarak; verinizin işlenip işlenmediğini öğrenebilir, bilgi isteyebilir, işlenme amacını ve amaca uygun kullanılıp
kullanılmadığını öğrenebilir, yurt içinde veya yurt dışında aktarıldığı kişileri bilebilir, yanlış veya eksik verinin
düzeltilmesini, şartları oluştuysa silinmesini veya yok edilmesini ve bunların aktarılan kişilere bildirilmesini isteyebilir,
yalnızca otomatik analizle aleyhinize çıkan bir sonuca itiraz edebilir, kanuna aykırı işleme nedeniyle uğradığınız zararın
giderilmesini talep edebilirsiniz.

Başvurunuzu kuyumcudefteri@outlook.com adresine gönderin. En geç 30 gün içinde ücretsiz yanıtlanır; işlem ayrıca bir maliyet
gerektirirse Kurulun belirlediği ücret istenebilir. Yanıt verilmezse veya yanıtı yetersiz bulursanız Kişisel Verileri Koruma
Kuruluna şikâyette bulunabilirsiniz.

## 6. Çocuklar

Uygulama işletmeler içindir; 18 yaş altına yönelik değildir.

## 7. Değişiklikler

Bu metin değişirse bu sayfa ve üstündeki tarih güncellenir.
