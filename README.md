# EgeDersbank tanıtım sitesi

Ege EEE öğrencilerinin ders kaynakları topluluğunu anlatan tek sayfalık, statik site. Hiçbir veri toplamaz.

Yayın: https://egedersbank.github.io

## Çalıştırma

- `npm install`: bağımlılıkları kurar (Node.js 22.12 ya da üstü)
- `npm run dev`: yerelde açar
- `npm run build`: `dist/` klasörüne derler

## Değiştirme

- Metin: `src/components/site/` içindeki bölüm dosyasını düzenle (`Acilis`, `Neden`, `Ispat`, `Rutbeler`, `Puan`, `Baslamak`, `Kurallar`, `Sorular`, `Kapanis`, `UstCubuk`, `AltBilgi`).
- Başlık, açıklama ve Telegram bağlantıları: `src/site.config.ts`.
- `CHANNEL_URL` duyuru kanalıdır (üst menüde "Duyurular", kapanışta "Duyuru kanalına katıl"); boşsa ikisi de görünmez.

`main` dalına her gönderim siteyi GitHub Pages'ta yayınlar.

## Lisans

[Astroship](https://github.com/surjithctly/astroship) şablonundan türetildi; lisans `LICENSE` dosyasındadır (GPL-3.0).
