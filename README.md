# 30 Aralık 2026

Çekim gününün planı. Tek sayfa: `index.html` (yaklaşık 12 MB, her şey içinde). Kurulum, derleme ya da veritabanı gerekmez.

Bu repo her güncellemede yeni sayfayı alır. Aşağıdaki yollardan birini bir kez kur; sonra alan adın kendiliğinden güncellenir. Dosyaları elle değiştirme, sonraki güncelleme üstüne yazar.

## Kolay yol: Cloudflare Pages, Netlify ya da Vercel

1. Yeni proje aç, bu GitHub reposunu bağla.
2. Framework: yok. Build komutu: boş. Yayın klasörü: `/` (ana klasör). Dal: `main`.
3. Projenin ayarlarından alan adını ekle.

Repo güncellenince site de kendiliğinden yenilenir.

## Kendi sunucun ya da cPanel

Bir kez:

```bash
git clone --depth 1 https://github.com/Berkozalp/30-aralik-2026.git ~/30-aralik-2026
cp ~/30-aralik-2026/index.html ~/30-aralik-2026/robots.txt ~/public_html/
```

Sonra cron'a ekle (5 dakikada bir bakar):

```
*/5 * * * * cd ~/30-aralik-2026 && git pull -q --ff-only && cp index.html robots.txt ~/public_html/
```

Sitenin klasörü `public_html` değilse yolu değiştir. Alan adında başka bir site varsa ana klasöre kopyalama, `index.html` onun üstüne yazar; bir alt klasör kullan (`public_html/30aralik/`).

## Claude ya da başka bir yapay zekâ kullanıyorsan

Şunu yapıştır:

> https://github.com/Berkozalp/30-aralik-2026 reposundaki siteyi ALAN-ADIM adresinde yayınla. README'yi oku. Repo güncellenince site de kendiliğinden güncellensin. O adreste başka bir site varsa üstüne yazma, önce bana sor.

## Bilmen gerekenler

- Şifre yok, adresi bilen herkes açar. Arama motorlarına kapalıdır.
- 30aralik.ordek.co'da "Planı kaydet" denince planı herkes görür. Başka bir adreste değişiklik yalnız yapan kişide görünür.
- Eski hâli görünüyorsa sayfayı yenile (Ctrl + F5).
