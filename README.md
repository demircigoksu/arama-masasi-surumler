<p align="center">
  <img src="varlik/logo_256.png" width="120" alt="Arama Masası">
</p>

<h1 align="center">Arama Masası</h1>

<p align="center">
Ürün adı yaz, arat, sonuçları Excel'e dök.<br>
Taşınabilir Windows uygulaması. Kurulum yok.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⤓ Son sürümü indir</b></a>
  &nbsp;·&nbsp;
  <a href="KULLANIM.md">Kullanım rehberi</a>
</p>

---

## Kurulum

`AramaMasasi.exe` dosyasını indir, istediğin klasöre koy, çift tıkla. Hepsi bu.

Python, Docker ya da başka bir şey kurman gerekmez. Uygulama kendi klasöründe
çalışır: ayarların `veri\` altına, çıktıların `Ciktilar\` altına yazılır.
Klasörü USB belleğe kopyalarsan ayarların da gelir, silersen hiçbir iz kalmaz.
Kayıt defterine ya da `AppData` altına hiçbir şey yazılmaz.

> Windows SmartScreen "bilinmeyen yayıncı" uyarısı verebilir. İmzalama
> sertifikası ücretli olduğu için exe imzasızdır. **Ek bilgi → Yine de çalıştır**
> ile açarsın. Güvenmek istemezsen aşağıdaki SHA-256 özetiyle dosyayı doğrula.

## Ne yapar

Bir ürün adı yazarsın, uygulama ilan ve üretici sayfalarını gezer, eşleşen
kayıtları tek bir tabloda toplar ve biçimli bir Excel dosyasına döker.

Her kayıt aynı şemaya çevrilir, böylece farklı siteler yan yana karşılaştırılabilir:
kaynak, başlık, yıl, durum, fiyat, TL karşılığı, özellikler, konum, bağlantı.

TL / EUR / USD / GBP otomatik tanınır ve TCMB'nin günlük satış kuruyla TL'ye çevrilir.

![Ana pencere](varlik/ekran/ana_koyu.png)

## Arama kaynağını sen seçersin

Uygulama hiçbir arama motoruyla birlikte gelmez, içinde hiçbir API anahtarı
yoktur. Kaynağı kullanan kişi kendisi sağlar.

| Kaynak | Ücretsiz sınır | Kredi kartı | Ne gerekir |
|---|---|---|---|
| **Site profilleri** | sınırsız | hayır | **Hiçbir şey.** Varsayılan kip |
| SearXNG | sınırsız | hayır | Kendi sunucun (Docker) |
| Serper | kayıtta 2.500 sorgu | hayır | serper.dev anahtarı |
| Tavily | ayda 1.000 kredi | hayır | tavily.com anahtarı |
| Anahtarsız | — | hayır | Bing/DuckDuckGo kazıma, güvenilmez |

## Gizlilik

Uygulama hiçbir kişisel veri içermez ve hiçbir yere göndermez. Girdiğin adres,
anahtar ve ayarlar yalnızca kendi bilgisayarındaki `veri\` klasöründe durur.
Aramalar doğrudan senin seçtiğin kaynağa gider, araya hiçbir sunucu girmez.

Lisanslı sürümde yalnızca hesap doğrulaması ve cihaz özeti (geri çevrilemez
bir karma) sunucuya gider.

## Neler çalışmaz

- **JavaScript ile yüklenen sayfalar.** Uygulama ham HTML okur.
- **Bot koruması olan siteler** (Cloudflare vb.). sahibinden.com ve arabam.com
  bu gruba giriyor.
- **İlan sitelerinin kendi araması.** Denenen sitelerin hiçbiri düz HTTP
  isteğine gerçek bir serbest metin araması dönmüyor.

## Nazik kullanım

İstekler arası bekleme değerini 0'a indirme. Kazıdığın sitenin `robots.txt`
dosyasına ve kullanım şartlarına uy. Ticari veri toplamadan önce kaynak sitenin
izin durumunu kontrol et.

---

Sorun ve istekler için [Issues](../../issues) sekmesini kullanabilirsin.
