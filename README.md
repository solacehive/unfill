# Unfill — Web Test & Privacy Pages

Bu depo **Unfill** (`v2.9.0-rc3`) oyununu GitHub Pages üzerinden tek bir HTTPS bağlantısıyla test etmek ve mağaza başvurularında kullanılacak gizlilik politikasını barındırmak için hazırlanmıştır.

## Dosyalar
- `index.html` — Oyunun güncel tek dosya sürümü (`Unfill_v2.9.0-rc3.html`)
- `privacy.html` — TR / EN Gizlilik Politikası sayfası (`#en` ile doğrudan İngilizce açılabilir)
- `site.webmanifest` ve ikon dosyaları (`favicon*`, `apple-touch-icon.png`, `icon-*.png`, `unfill-favicon.svg`) — Tarayıcı ve Ana Ekrana Ekle (PWA) desteği
- `.nojekyll` — GitHub Pages'in dosyaları olduğu gibi yayınlamasını sağlar

## GitHub Pages Yayınlama
1. Tüm dosyaları bu deponun kök dizinine yükle.
2. Depo ayarlarında **Settings → Pages → Build and deployment** bölümüne git.
3. **Source:** `Deploy from a branch`, **Branch:** `main` / `/ (root)` seçip **Save** de.
4. Birkaç dakika içinde yayına girer:
   - Oyun test linki: `https://<kullanici>.github.io/<depo>/`
   - Gizlilik politikası (TR/EN): `https://<kullanici>.github.io/<depo>/privacy.html`
