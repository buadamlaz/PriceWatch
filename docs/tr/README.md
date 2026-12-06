<p align="center">
  <img src="../../assets/logo/pricewatch-logo-256.png" width="128" alt="PriceWatch logosu">
</p>

<h1 align="center">PriceWatch</h1>

<p align="center">
  <b>Fiyatını belirle, gerisini biz izleriz.</b><br>
  Her online mağazada fiyat takibi. Hedefini belirle, düşünce haber al.<br>
  Hesap yok. Reklam yok. İzleme yok.
</p>

<p align="center">
  <a href="../../README.md">English</a> · <b>Türkçe</b> · <a href="../de/README.md">Deutsch</a> · <a href="../es/README.md">Español</a> · <a href="../fr/README.md">Français</a> · <a href="../ru/README.md">Русский</a><br>
  <a href="PRIVACY.md">Gizlilik Politikası</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="https://img.shields.io/badge/Chrome%27a%20ekle-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome'a ekle" height="40"></a>
</p>

## PriceWatch nedir?

PriceWatch, ürün fiyatlarını sizin yerinize izleyen bir Chrome eklentisidir. Herhangi bir mağazada
fiyata sağ tıklayın, ödemeye razı olduğunuz fiyatı belirleyin; PriceWatch sayfayı arka planda kontrol
eder. Fiyat hedefinize düştüğünde hemen haberiniz olur.

Sabit bir "desteklenen mağazalar" listesi yoktur, her sitede çalışır: fiyatı gösterirsiniz, PriceWatch
nerede olduğunu hatırlar.

## Öne çıkanlar

- 🎯 **Her online mağazada çalışır.** Fiyata sağ tıklayın, seçin, bitti. Parçalara bölünmüş
  fiyatlar (`100` ve `,84` ayrı ayrı gibi) otomatik tanınır.
- ⚡ **İki tarama modu.** Sıradan sayfalar için hızlı mod, fiyatı JavaScript ile oluşturan mağazalar
  için tam sayfa yükleme. Otomatik algılama doğru olanı seçer.
- ⏱️ **Kendi takviminiz.** Her ürün için birkaç dakikada ya da birkaç saatte bir kontrol.
- 🔔 **İstediğiniz gibi bildirim.** Görmediğiniz her indirim için araç çubuğu ikonunda kırmızı sayaç; ayrıca tarayıcı bildirimi, ses (9 seçenek), kendi
  Telegram botunuz, Gotify veya webhook (Discord, Slack ve diğerleri).
- 📈 **Fiyat geçmişi.** Her kontrolün grafiği ve bir öncekine göre yüzde değişim.
- 🗂️ **Kategoriler.** Ürünleri kategori ve alt kategorilere ayırın, hepsinde arama yapın.
- 🔒 **Gizlilik odaklı.** Hesap yok, analitik yok, kendi sunucumuz yok. Listeniz tarayıcınızda kalır.
- 🌓 **Aydınlık veya karanlık.** Varsayılan olarak tarayıcınıza uyar; güneş/ay anahtarıyla istediğiniz an değiştirin.
- 🌍 **6 dil.** English, Türkçe, Deutsch, Español, Français, Русский.

## Nasıl çalışır?

1. Bir ürün sayfası açın ve fiyata sağ tıklayın → **Bu fiyatı takip et**.
2. Onaylamak için fiyat elementine tıklayın.
3. Hedef fiyatı ve kontrol sıklığını belirleyip kaydedin.
4. PriceWatch sayfayı düzenli olarak kontrol eder ve fiyat hedefinize ulaşınca sizi bilgilendirir.

Yeni bir sitede ilk kez ürün takip ettiğinizde Chrome, PriceWatch'ın o siteyi okumasına izin vermenizi
ister. PriceWatch hiçbir zaman tüm sitelere tek seferde erişim istemez.

## Ekran görüntüleri

**Tüm takipleriniz tek bakışta**: güncel fiyat, hedef, değişim ve sonraki kontrol.

![Takip listesi](../../assets/screenshots/tr/1-trackers.png)

**Her ürün için fiyat geçmişi**, burada karanlık temada.

![Grafikli ürün detayı](../../assets/screenshots/tr/2-detail-dark.png)

**Ürün ekleme**: sayfadaki fiyata sağ tıklayın, sonra hedef fiyatınızı girin. Para birimi ve sayı biçimi sizin için algılanır.

![Fiyat takibi ekleme](../../assets/screenshots/tr/3-add-tracker.png)

**Ayarlar**: dil, bildirim sesi, Telegram, Gotify ve webhook'lar.

![Ayarlar](../../assets/screenshots/tr/4-settings-dark.png)

<sub>Ekran görüntülerinde örnek veriler kullanılmıştır.</sub>

## Bildirim kanalları

| Kanal | Gerekenler |
|---|---|
| Tarayıcı bildirimi | Hiçbir şey |
| Ses | Hiçbir şey (Ayarlar'dan 9 sesten birini seçin) |
| Araç çubuğu sayacı | Hiçbir şey. Her zaman açık: görmediğiniz indirimleri sayar, PriceWatch'ı açınca sıfırlanır |
| Telegram | Kendi bot token'ınız ve sohbet kimliğiniz (@BotFather'dan) |
| Gotify | Gotify sunucu adresiniz ve bir uygulama token'ı |
| Webhook | JSON POST kabul eden herhangi bir adres. Discord ve Slack webhook'ları doğrudan çalışır |

## Gizlilik

PriceWatch'ın kullanıcı hesabı, analitiği, reklamı ve kendi sunucusu yoktur. Yalnızca takip etmeyi
seçtiğiniz ürün sayfalarına ve kurduysanız kendi Telegram botunuza, Gotify sunucunuza veya
webhook'unuza bağlanır. Ürünleriniz, fiyat geçmişiniz ve ayarlarınız tarayıcınızdan hiç çıkmaz.

[Gizlilik Politikası](PRIVACY.md)'nın tamamını okuyun.

## Sürüm notları

[CHANGELOG.md](../../CHANGELOG.md) dosyasına bakın.

## İletişim

Soru, fikir veya hata bildirimi için lütfen bu depoda bir issue açın.
