# Arama Masası Kullanım Rehberi

Aynı anlatım uygulamanın içinde de var: **Nasıl kullanılır** düğmesi.

## İlk açılış

`AramaMasasi.exe` dosyasını bir klasöre koy ve çift tıkla. Kurulum yok. Uygulama
kendi klasöründe çalışır:

```
AramaMasasi\
  AramaMasasi.exe
  veri\            ayarların, oturum bilgin, üç saatlik tarama önbelleği
  Ciktilar\        ürettiğin Excel dosyaları
```

Lisanslı sürümde önce giriş penceresi açılır. E-posta ve parolanı yöneticin verir.
İlk girişte bulunduğun bilgisayar lisansına kaydedilir.

![Giriş penceresi](varlik/ekran/giris.png)

## Arama

Ürünü yaz, Enter'a bas. Uygulama ilanları okur, listeler, yeni ve ikinci el için
ayrı ayrı medyan fiyatı çıkarır.

![Ana pencere](varlik/ekran/ana_koyu.png)

Tarama bir kez yapılır. Süzgeçleri değiştirince siteye yeniden gidilmez, liste,
grafik ve özet anında güncellenir.

### Kaynaklar

| Kaynak | Ne gerekir | Ne yapar |
|---|---|---|
| **Autoline ilanları** | Hiçbir şey | Ürün türünün kategori sayfalarını okur |
| **Web araması** | Ayarlar'da SearXNG adresi ya da Serper / Tavily anahtarı | Arama sonuçlarını tek tek gezer |
| **Kendi sitelerim** | `veri\profiller.json` dosyası | Eklediğin sayfaları okur |

Autoline'da tür boş bırakılırsa sorgudan anlaşılır. Site sık istekte engellediği
için sayfalar arasında iki saniye beklenir; taranan tür üç saat saklanır.

Web aramasının anahtarsız seçeneği Bing ve DuckDuckGo'yu kullanır, çoğu zaman
engellenir. Sorguyla ilgisiz sonuçlar gezilmez, uygulama bunu açıkça söyler.

### SearXNG kurmak

```bash
docker run -d --name searxng -p 8080:8080 searxng/searxng
```

`searxng/settings.yml` içinde JSON çıktısını aç, konteyneri yeniden başlat:

```yaml
search:
  formats:
    - html
    - json
```

Ayarlar'a `http://localhost:8080` yazıp **Bağlantıyı dene** düğmesine bas.

## Süzgeçler

| Süzgeç | Anlamı |
|---|---|
| Hacim ± | `70 ± 5` yazarsan 65 ile 75 m³ arası gelir. Sorguda ölçü varsa kendiliğinden dolar |
| Kelimeler | Hepsi geçsin, biri yeter ya da kelimeye bakma |
| Durum | Yeni, ikinci el ya da ikisi |
| Çıkarılacak marka ya da kelime | Virgülle ayrılır. Kendi firmanı yazarsan özet yalnız rakipleri gösterir |
| Yalnız fiyatı yazan ilanlar | "Fiyat sorunuz" ilanlarını gizler |
| Çinli markaları çıkar | Marka adına, konuma ve siteye bakar |

Altta her süzgeçten sonra kaç ilan kaldığı yazar. Liste boşsa en yakın hacimler
önerilir.

## Liste, grafik, Excel

- Sütun başlığı sıralar, çift tık ilanı tarayıcıda açar.
- Sağ tık menüsünden bağlantı kopyalanır ya da ilan listeden ve özetten çıkarılır.
- Grafikte her nokta bir ilan, dik çizgi medyandır. Noktaya tıklayınca ilan listede seçilir.
- Dövizli fiyatlar TCMB satış kuruyla çevrilir. Kur alınamazsa uyarı çıkar.
- 1.000 €'nun altındaki dorse fiyatı doldurma sayılır, özete ve grafiğe girmez.
- **Excel'e aktar** ekranda ne varsa onu yazar: Özet, İlanlar ve grafik verisi.

Kısayollar: Enter ara, Esc durdur, Ctrl+L sorguya git, Ctrl+E Excel, Delete ilanı çıkar.

## Kendi siteni eklemek

`veri\profiller.json`:

```json
[
  {
    "ad": "Örnek site",
    "sayfa": 10,
    "url": "https://site.com/liste?page={page}",
    "satir": "div.urun-karti"
  }
]
```

`satir`, bir ilanı saran öğenin CSS seçicisidir. Boş bırakırsan uygulama tekrar
eden blokları kendisi arar. Uygulamayı yeniden açınca kaynak görünür.

## Neler çalışmaz

- İçeriği JavaScript ile yüklenen sayfalar.
- Bot koruması olan siteler: sahibinden.com ve arabam.com.

## Hesap ve veriler

İnternet kesilirse uygulama son lisans doğrulamasından sonra 72 saat çalışır.
Hesaptan çıkmak için Ayarlar'ı kullan. Adres, anahtar ve ayarların yalnız `veri`
klasöründe durur; klasörü silersen iz kalmaz.
