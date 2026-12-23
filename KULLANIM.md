# Arama Masası · Kullanım Rehberi

Bu rehber uygulamayı ilk kez açandan, kendi kaynağını ekleyene kadar her adımı
anlatır. Uygulamanın içinde de **Nasıl kullanılır** düğmesiyle aynı anlatıma
ulaşırsın.

---

## 1. İlk açılış

`AramaMasasi.exe` dosyasını bir klasöre koy ve çift tıkla. Kurulum yok.

Uygulama kendi klasöründe çalışır:

```
AramaMasasi\
  AramaMasasi.exe
  veri\            ← ayarların, profillerin, oturum bilgin
  Ciktilar\        ← ürettiğin Excel dosyaları
```

Klasörü USB belleğe kopyalarsan ayarların da gelir. Silersen hiçbir iz kalmaz,
kayıt defterine ya da `AppData` altına hiçbir şey yazılmaz.

Lisanslı sürümde önce giriş penceresi açılır. E-posta ve parolanı yöneticin
verir. İlk girişte bulunduğun bilgisayar lisansına kaydedilir.

![Giriş penceresi](varlik/ekran/giris.png)

İlk açılışta kullanım rehberi kendiliğinden gelir. Sonra istediğin an üstteki
**Nasıl kullanılır** düğmesiyle açarsın.

---

## 2. Ekranı tanıyalım

![Ana pencere](varlik/ekran/ana_koyu.png)

| Bölge | Ne işe yarar |
|---|---|
| Üstteki geniş kutu | Sorgu. Enter'a basmak da arar |
| **ARA** | Taramayı başlatır |
| **Durdur** | Taramayı keser, o ana kadar bulunanlar tabloda kalır |
| **Nasıl kullanılır** | Bu rehberin uygulama içindeki hâli |
| **Açık tema / Koyu tema** | Tema değiştirir, seçimin kaydedilir |
| Sol sütun | Arama kaynağı ve tarama ayarları |
| Orta tablo | Sonuçlar |
| Alt satır | Özet ve hesap bilgisi |

---

## 3. Arama kaynağını seç

Uygulama **hiçbir arama motoruyla birlikte gelmez**, içinde hiçbir API anahtarı
yoktur. Kaynağı sen sağlarsın. Mod seçimi sorgunun hemen altındadır.

### Site profilleri · hiçbir şey kurmadan

Varsayılan kip. `veri\profiller.json` dosyasındaki kategori sayfalarını gezer,
sonuçları kendi bilgisayarında filtreler.

Arama motoru, API anahtarı, Docker, hesap: hiçbiri gerekmez. Yeni bir siteyi
taramak istersen profiller dosyasına satır eklersin (bkz. bölüm 7).

### Web araması · bir arama kaynağı gerekir

Sorguyu bir arama kaynağında çalıştırır, çıkan sonuç sayfalarını tek tek gezer
ve her sayfadan kayıt çıkarır. Pazaryeri, sözlük, sosyal medya ve yetişkin
siteleri otomatik elenir.

Dört seçenek:

| Seçenek | Ne gerekir | Sınır |
|---|---|---|
| **SearXNG** | Kendi sunucun (Docker) | Sınırsız, anahtar yok, kart yok |
| **Serper** | serper.dev anahtarı | Kayıtta 2.500 sorgu, kart istemiyor |
| **Tavily** | tavily.com anahtarı | Ayda 1.000 kredi, kart istemiyor |
| **Anahtarsız** | Hiçbir şey | Bing/DuckDuckGo kazıma, güvenilmez |

Seçtiğin kaynağın adresini ya da anahtarını sol sütundaki kutuya yazarsın.
Değer `veri\ayarlar.json` dosyasına kaydedilir, bir daha sormaz.

**Anahtarsız seçeneği hakkında dürüst olalım:** Bing ve DuckDuckGo'yu doğrudan
kazımak bot korumasına takılabilir ve sorguyla tamamen alakasız sonuçlar
dönebilir. Ciddi iş için SearXNG ya da Serper kullan.

### SearXNG kurmak istersen

Docker gereken tek seçenek bu, karşılığında sınırsız ve kotasız arama veriyor.

```bash
docker run -d --name searxng -p 8080:8080 searxng/searxng
```

Konteyner `searxng/settings.yml` dosyasını oluşturur. JSON API'yi açmak için
içine şunu ekle:

```yaml
search:
  formats:
    - html
    - json
```

Sonra `docker restart searxng`. Uygulamada adresi `http://localhost:8080` yaz
ve **Bağlantıyı dene** düğmesine bas. Çalışıyorsa kaç sonuç döndüğünü söyler,
JSON kapalıysa 403 verir ve ne yapman gerektiğini yazar.

---

## 4. Sorgu yazmanın kuralları

```
70 m3 akordiyon damper
```

**Ölçü yaz.** `70 m3` yazarsan yalnızca 70 m³ geçen kayıtlar alınır. Ölçüyü
kaldırırsan tüm ölçüler gelir. `m3`, `litre`, `ton`, `kg` tanınır.

**Alan kelimesi ekle.** Tek başına `akordiyon` yazarsan arama motoru müzik
aleti sonuçları getirir. `akordiyon damper hurda dorse` gibi alanı belli eden
kelimeler ekle.

**Eş anlamlılar otomatik genişler.** Yabancı sitelerdeki kayıtlar da yakalanır:

| Yazdığın | Ayrıca aranan |
|---|---|
| akordiyon | akordeon, accordion, harmonika |
| damper | tipper, kipper, benne, wywrotka |
| hurda | scrap, schrott, złom |
| dorse | yarı römork, semi-trailer, treyler |

**Sonuç çıkmazsa** sırayla dene:

1. **Gevşek eşleşme** kutusunu işaretle (kelimelerin hepsi yerine biri yeterli olur)
2. Ölçüyü kaldır
3. Daha genel bir kelime kullan
4. Derinliği artır

---

## 5. Tarama ayarları

**Derinlik.** Kaç sonuç ya da kaç sayfa gezileceği. 20 iyi bir başlangıç.
Yükseltirsen daha çok kayıt bulur ama tarama uzar.

**Bekleme (sn).** İstekler arasındaki bekleme. 0'a indirme: karşı siteyi yorar
ve seni engelleyebilir. 0.5 ile 1 arası makul.

**Gevşek eşleşme.** Sorgudaki kelimelerin hepsi yerine birinin geçmesi yeterli
olur. Sonuç gelmediğinde aç.

**Excel'e grafik ekle.** Özet sayfasına fiyat grafiği koyar.

Tarama sırasında **Durdur** ile istediğin an kesersin, bulunanlar tabloda kalır.

---

## 6. Sonuçlar ve Excel

Fiyatı olan satırlar yeşil görünür. Bir satıra **çift tıklayınca** ilan
tarayıcında açılır.

Alt satırdaki özet: kaç kayıt bulundu, kaçında fiyat var, kaçı "teklif üzerine",
toplam kaç kayıt tarandı.

TL / EUR / USD / GBP otomatik tanınır ve TCMB'nin o günkü satış kuruyla TL'ye
çevrilir.

**Excel'e aktar** düğmesi `Ciktilar` klasörüne yazar. **Çıktı klasörü** ile
başka bir yer seçebilirsin. Dosyada üç sayfa olur:

| Sayfa | İçerik |
|---|---|
| **Ozet** | Sorgu, tarih, TCMB kuru, kaynak dağılımı, TL fiyat istatistiği (en düşük, medyan, ortalama, en yüksek, sıfır/yeni medyanı) + grafik |
| **Kayitlar** | Tüm kayıtlar: başlık dondurma, otofiltre, tıklanabilir bağlantılar |
| **Arama Sonuclari** | Web araması kipinde hangi sonuç gezildi, hangisi elendi, hangisinden kaç kayıt çıktı |

Fiyatı yayınlanmamış kayıtlar da tabloya girer. "Teklif üzerine" çalışan bir
pazarda bu bilginin kendisi de sonuçtur.

---

## 7. Kendi kaynağını ekleme

`veri\profiller.json` dosyasını Not Defteri ile aç ve satır ekle:

```json
{
  "ad": "Örnek site - kategori",
  "tip": "kategori",
  "sayfa": 10,
  "url": "https://site.com/liste?page={page}",
  "satir": "div.urun-karti"
}
```

| Alan | Açıklama |
|---|---|
| `ad` | Tabloda "Kaynak" sütununda görünür |
| `url` | `{page}` sayfa numarası, `{q}` sorgu. `{q}` varsa sitenin kendi araması kullanılır |
| `satir` | Bir kaydı saran HTML öğesinin CSS seçicisi. Boş bırakırsan uygulama tekrar eden blokları kendisi bulur |
| `sayfa` | Kaç sayfa gezileceği |

**Seçiciyi nasıl bulurum?** Tarayıcıda sayfayı aç, bir ilana sağ tıkla →
**İncele**. Açılan panelde ilanı saran `div` öğesini bul, `class` değerine bak.
`class="item product-card"` ise seçicin `div.item` olur. Kısa olanı seç.

Dosyayı kaydet ve uygulamayı yeniden başlat.

---

## 8. Neler çalışmaz

**JavaScript ile yüklenen sayfalar.** Uygulama ham HTML okur. Sayfada veri
görünüyor ama 0 kayıt çıkıyorsa içerik tarayıcıda JavaScript ile geliyordur.
O site için bu araç yetmez.

**Bot koruması.** Cloudflare ve benzeri koruması olan siteler açılmaz.
sahibinden.com ve arabam.com bu gruba giriyor.

**İlan sitelerinin kendi araması.** Denenen ilan sitelerinin hiçbiri düz HTTP
isteğine gerçek bir serbest metin araması dönmüyor. Autoline'ın arama ucu 0
sonuç veriyor, MakinaTürkiye parametreyi yok sayıp aynı vitrini döndürüyor.
Bu yüzden site profilleri kipi kategoriyi gezip yerelde filtreliyor.

---

## 9. Lisans, cihaz ve gizlilik

Uygulama hesapla açılır. Lisansın kaç cihazda kullanılabileceğini yönetici
belirler. İlk girişte bulunduğun bilgisayar kaydedilir; limit doluysa yeni
cihazda açılmaz, yöneticiden eski cihazı sildirmen gerekir.

Uygulama açıkken lisans 30 dakikada bir yeniden doğrulanır. İnternet kesilirse
son başarılı doğrulamadan sonra **72 saat** çevrimdışı çalışmaya devam eder.

**Gizlilik.** Uygulama hiçbir kişisel veri içermez ve hiçbir yere göndermez.
Girdiğin adres, anahtar ve ayarlar yalnızca kendi bilgisayarındaki `veri\`
klasöründe durur. Aramalar doğrudan senin seçtiğin kaynağa gider, araya hiçbir
sunucu girmez. Lisans doğrulaması yalnızca hesabını ve cihaz özetini taşır.

---

## 10. Sorun giderme

| Belirti | Sebep ve çözüm |
|---|---|
| "Eşleşme yok" ama kayıt tarandı | Sorgu fazla dar. Gevşek eşleşmeyi aç, ölçüyü kaldır |
| 0 kayıt tarandı | Site açılmadı: bot koruması ya da JS ile yüklenen içerik |
| SearXNG testi 403 | JSON API kapalı. `settings.yml` içine `formats: [html, json]` ekle, konteyneri yeniden başlat |
| SearXNG testi "Bağlanılamadı" | Docker çalışmıyor ya da port farklı |
| Alakasız sonuçlar | Anahtarsız kipi kullanıyorsun. SearXNG ya da Serper'a geç |
| "Cihaz limiti dolu" | Yöneticiden eski cihazı sildir |
| "Lisans süresi dolmuş" | Yöneticiye başvur |
| Tarama çok yavaş | Bekleme süresini düşür (0.5'in altına inme), derinliği azalt |
