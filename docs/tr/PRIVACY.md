# PriceWatch Gizlilik Politikası

[English](../../PRIVACY.md) · **Türkçe** · [Deutsch](../de/PRIVACY.md) · [Español](../es/PRIVACY.md) · [Français](../fr/PRIVACY.md) · [Русский](../ru/PRIVACY.md)

_Son güncelleme: 5 Aralık 2026_

_Esas metin [İngilizce sürümdür](../../PRIVACY.md); bu çeviri bilgilendirme amaçlıdır._

PriceWatch, seçtiğiniz web sayfalarındaki ürün fiyatlarını takip eden bir Chrome eklentisidir. Bu
politika, eklentinin hangi verileri işlediğini ve bu verilerin nereye gittiğini açıklar.

## Kısaca

- Hesap yok, oturum açma yok.
- Analitik yok, hata raporlama yok, reklam yok, izleme yok.
- PriceWatch'ın kendi sunucusu yoktur. Verileriniz bize hiçbir zaman ulaşmaz.
- Kaydettiğiniz her şey tarayıcınızın yerel eklenti depolamasında kalır.

## Cihazınızda saklanan veriler

PriceWatch aşağıdakileri yalnızca bilgisayarınızdaki Chrome yerel eklenti depolamasında
(`chrome.storage`) saklar:

- Takip ettiğiniz ürünler: sayfa adresi (URL), verdiğiniz ad, fiyatın sayfadaki konumu (CSS
  seçici), hedef fiyatınız, kontrol sıklığı ve bildirim tercihleriniz.
- Her ürünün fiyat geçmişi (son 200 kontrole kadar).
- Kategorileriniz ve ayarlarınız (dil, ses, varsayılan bekleme süresi).
- Kurduysanız: Telegram bot token'ınız ve sohbet kimliğiniz, Gotify sunucu adresiniz ve token'ınız,
  webhook adresiniz.
- Kurulumda oluşturulan rastgele bir kimlik. Cihazınızdan hiç çıkmaz ve şu an kullanılmamaktadır.
- Sorun giderme için her ürünün en son kontrolündeki sayfa içeriğinin bir kopyası. Bu kopya
  geçicidir ve tarayıcı kapandığında silinir.

Bu veriler Google hesabınızla eşitlenmez ve bize gönderilmez. Eklentiyi kaldırdığınızda silinir.

## Ağ bağlantıları

PriceWatch internete yalnızca şu amaçlarla bağlanır:

1. **Takip ettiğiniz ürün sayfaları.** Güncel fiyatı okumak için PriceWatch her takip edilen sayfayı
   belirlediğiniz sıklıkta yükler. Hızlı modda sayfa çerezleriniz olmadan indirilir. Tam sayfa
   modunda sayfa, sanki siz ziyaret etmişsiniz gibi küçültülmüş bir tarayıcı penceresinde açılır;
   yani mağaza, çerezleri de dahil olmak üzere tarayıcınızdan normal bir ziyaret görür.
2. **Kendi kurduğunuz bildirim servisleri.** Bir fiyat hedefinize ulaştığında ve bunları
   etkinleştirdiyseniz, PriceWatch kısa bir mesajı (ürün adı, fiyat ve sayfa adresi) doğrudan
   tarayıcınızdan şunlara gönderir:
   - Telegram (`api.telegram.org`), kendi botunuz üzerinden,
   - kendi Gotify sunucunuz,
   - girdiğiniz webhook adresi (örneğin Discord veya Slack).

   Bu servisler üçüncü taraflarca, kendi gizlilik politikaları kapsamında işletilir.

PriceWatch başka hiçbir yere veri göndermez.

## İzinler

- **Site erişimi** her seferinde tek bir site için, yalnızca o sitede bir ürünü takip etmeye
  başladığınızda veya bir bildirim servisi kurduğunuzda istenir. Chrome'un eklenti ayarlarından
  istediğiniz zaman geri alabilirsiniz.
- **Komut dosyası / etkin sekme**: baktığınız sayfada fiyatı seçebilmeniz ve tam sayfa modunda
  fiyatı okuyabilmek için.
- **Depolama, alarmlar**: listenizi kaydetmek ve kontrolleri zamanında çalıştırmak için.
- **Bildirimler, offscreen**: tarayıcı bildirimlerini göstermek ve uyarı sesini çalmak için.
- **Bağlam menüleri**: sağ tık menüsündeki "Bu fiyatı takip et" öğesi için.
- **Declarative net request**: kurduğunuz bildirim servislerine giden isteklerden eklentinin
  `Origin` başlığını kaldırmak için; bazı sunucular bu başlığı taşıyan istekleri reddeder. Başka
  hiçbir trafikte kullanılmaz.

## Çocuklar

PriceWatch çocuklara yönelik değildir ve bilerek çocuklardan veri işlemez.

## Değişiklikler

Bu politika değişirse yeni sürüm, yeni tarihiyle burada yayınlanır.

## İletişim

Lütfen bu GitHub deposunda bir issue açın.
