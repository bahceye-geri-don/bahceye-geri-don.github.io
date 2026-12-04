# Bahçeye Geri Dön

Aile büyüklerimizin çocukken sokakta oynadığı, bugün unutulmaya yüz tutan geleneksel oyunları tanıtan web uygulaması.

Bu uygulama, Kayseri Özel AS Fen Lisesinde yürütülen “Bahçeye Geri Dön: Kaybolan Geleneksel Takım Oyunlarının Lise Öğrencilerinin Geleneksel Oyunlara Yönelik Tutumlarına Etkisi” adlı TÜBİTAK 2204-A projesinin ürünüdür.

## Dosya yapısı

```
index.html      Sayfanın iskeleti
css/style.css   Tüm biçimlendirme
js/script.js    Oyun verileri, filtreler, çizimler ve oyun penceresi
```

## GitHub Pages ile yayımlama

1. GitHub'da yeni bir depo oluşturun (ör. `bahceye-geri-don`).
2. Bu klasördeki dosyaları klasör yapısını bozmadan depoya yükleyin (“Add file → Upload files”).
3. Deponun **Settings → Pages** bölümünde kaynak olarak `main` dalını ve `/ (root)` klasörünü seçip kaydedin.
4. Birkaç dakika sonra site `https://KULLANICI-ADI.github.io/bahceye-geri-don/` adresinde yayında olur.

## Oyun eklemek ya da düzenlemek

Oyunlar `js/script.js` dosyasındaki `G` dizisinde tutulur. Yeni bir oyun eklemek için mevcut bir oyunun kaydını kopyalayıp alanlarını (ad, tür, yöre, adımlar, sözler vb.) değiştirmeniz yeterlidir.
