# TDA Volt

TDA Volt, elektriğin temel kavramlarını Türkçe ve mobil uyumlu, etkileşimli bir eğitim demosuyla tanıtır.

## Özellikler

* Elektrik konularını anlatan eğitim kartları
* Düşük gerilim kavramlarını gösteren basit devre simülasyonu
* Dört seviyede, seviye başına altı soruluk mini sınav; karışık şıklar, isteğe bağlı ipucu, yanlışları gözden geçirme ve en iyi skor
* Ohm Kanunu, direnç renk kodu ve enerji tüketimi araçları
* Tüm seviyelerden rastgele sorular getiren karışık deneme
* 12 kavram kartında örnekli kısa anlatım
* Cihaz ayarına göre açık veya koyu tema
* Temel konular hakkında önceden hazırlanmış örnek yanıtlar veren demo asistan
* Telefona eklenebilir; bir kez açıldıktan sonra internetsiz de çalışır
* Mobil uyumlu tasarım, çizimler ve animasyonlar

Bu sürüm tek bir HTML dosyasından oluşur; harici kütüphane, derleme adımı veya sunucu tarafı kodu gerektirmez.

## Dosya yapısı

```text
.
├── README.md
├── LICENSE
└── voltusta/
    ├── index.html
    ├── manifest.webmanifest
    ├── sw.js
    ├── icon-192.png
    └── icon-512.png
```

## Yerel önizleme

Python 3 kuruluysa terminalde şu komutları çalıştır:

```bash
cd voltusta
python3 -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini aç. `voltusta/index.html` dosyasını doğrudan tarayıcıda açmak da mümkündür.

## GitHub ve Vercel ile yayınlama

1. GitHub’da yeni bir depo oluştur.
2. `README.md`, `LICENSE` ve `voltusta/` klasöründeki dosyaları yukarıdaki yapıyı koruyarak yükle.
3. Vercel’de **Add New → Project** seçip GitHub deposunu içe aktar.
4. **Root Directory** olarak `voltusta` klasörünü seç.
5. Framework sorulursa **Other** seç; build komutu gerekmez. Çıktı klasörü istenirse `.` kullan.
6. **Deploy**’a bas. Sonraki GitHub commit’lerin Vercel’de yeni dağıtımları tetikler.

## Lisans

Bu proje Apache License 2.0 altında lisanslanmıştır. Lisansın tam metnini içeren `LICENSE` dosyasını depo köküne ekle.

## Önemli notlar

* Asistan bu sürümde yalnızca önceden yazılmış örnek yanıtları verir; canlı yapay zekâ bağlantısı, kullanıcı hesabı veya veri saklayan bir arka uç yoktur. Sınav ilerlemesi yalnızca kullanıcının tarayıcısında (`localStorage`) saklanır.
* Site eğitim ve temel kavramları tanıtma amaçlıdır; gerçek tesisat veya enerjili ekipman üzerinde çalışma talimatı değildir. Şebeke elektriğiyle çalışma uygun eğitim, yetkilendirme ve geçerli güvenlik prosedürleri gerektirir.
