<p align="center">
  <img src="varlik/logo_256.png" width="128" alt="Arama Masası">
</p>

<h1 align="center">Arama Masası</h1>

<p align="center">
Dorse ve treyler ilanlarında fiyat araştırması.<br>
Ürünü yaz, medyanı gör, listeyi Excel'e aktar.
</p>

![Ana pencere](varlik/ekran/ana_koyu.png)

## Ne yapar

`70 m3 akordiyon damper` yazarsın. Uygulama Autoline'ın ilgili kategorilerini
okur, ilanları hacim, yıl, durum, fiyat, satıcı ve konumuyla listeler, yeni ve
ikinci el için ayrı ayrı medyan çıkarır.

- **Süzgeçler anında çalışır.** Tarama bir kez yapılır; hacim payı, durum, kelime
  ve marka süzgeçleri siteye yeniden gitmez.
- **Yabancı ilanlar da yakalanır.** Akordiyon için accordion, damper için tipper,
  hurda için scrap gibi karşılıklar kendiliğinden aranır.
- **Kur çevrilir.** TL, EUR, USD ve GBP fiyatlar TCMB satış kuruyla çevrilir.
- **Excel ekrandakini yazar.** Özet, ilan listesi ve grafik.
- **İsteğe bağlı web araması.** SearXNG, Serper ya da Tavily hesabını sen verirsin.

## Kurulum

`AramaMasasi.exe` dosyasını [sürümler sayfasından](https://github.com/demircigoksu/arama-masasi-surumler/releases/latest)
indir, bir klasöre koy, çift tıkla. Windows 10 ya da 11 (64 bit) yeterli.

Exe imzasız olduğu için Windows SmartScreen uyarı gösterebilir: **Ek bilgi**,
sonra **Yine de çalıştır**.

Ayarların ve çıktıların exe'nin yanındaki `veri` ve `Ciktilar` klasörlerinde
durur. Kayıt defterine bir şey yazılmaz.

## Hesap

Uygulama hesapla açılır, hesabı yönetici verir. Lisans bilgisayara bağlıdır.
Uygulama API anahtarı içermez; girdiğin anahtarlar bilgisayarından çıkmaz,
yalnız ait olduğu arama servisine gider.

Ayrıntılı anlatım: [KULLANIM.md](KULLANIM.md)

## Sınırlar

- JavaScript ile yüklenen ve bot koruması olan siteler okunamaz
  (sahibinden.com, arabam.com).
- Özet yalnız fiyatını yazan ilanlardan çıkar. Az fiyatlı ilan varsa medyanı kesin
  sayma, hacim payını artırıp örneği büyüt.
