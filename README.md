# Işıkhane

Kurgusal bir İstanbul gayrimenkul ajansı için tek sayfalık, koyu tonlu site taslağı.
Sayfayı kaydırdıkça gün ilerler: arka plandaki fotoğraflar geceden şafağa, öğleye, altın saate ve tekrar geceye geçer.

## İçinde ne var

- Derinlik haritalarıyla WebGL'de üç boyutlu paralaks veren fotoğraf sahnesi (WebGL yoksa düz fotoğraf katmanlarına döner)
- Three.js ile etkileşimli ışık maketi: ev, tarih (21 Haziran, 21 Mart, 21 Aralık) ve saat seçilir, güneşin odaya girişi gerçek zamanlı gölgelerle izlenir
- Dört ilanlı portföy; her ilan için fotoğraflar, temsili kat planında oda oda güneş ve yıl boyu ışık süreleri olan tam ekran detay sayfası
- Hizmetler, süreç ve randevu formu (form bir yere gönderim yapmaz)

## Çalıştırma

Derleme adımı yok; `index.html` ve `img/` klasörü yeterli. Klasörde basit bir sunucu açın:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini açın. `index.html` dosyasına çift tıklamak da çalışır, ancak tarayıcılar yerel dosyalarda WebGL dokularını engellediği için arka plan sade sürüme düşer.

Three.js, GSAP ve Lenis CDN'den, yazı tipleri Google Fonts'tan yüklenir; bu yüzden internet bağlantısı gerekir.

## Notlar

- Tasarım taslağıdır. Marka, ilanlar, fiyatlar ve ofis bilgisi örnektir; gerçek bir şirketi ya da evi anlatmaz.
- Fotoğraflar Pexels'ten alınmıştır (Pexels lisansı) ve temsilidir; ilanlardaki evleri göstermez.
- Güneşin konumu 41° kuzey enlemi için hesaplanır; maket ve kat planları temsilidir.
