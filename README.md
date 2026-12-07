# Celikbas Studio — Official Website (`celikbasstudio.com`)

**Celikbas Studio** resmi çift dilli (İngilizce & Türkçe) web sitesi. Bu repo sitenin kaynağıdır; `main` dalı canlı siteye otomatik yayınlanır.

Oyunlar: **Prizmic**, **Ravel**, **The Coffee Stand**, **Coffee Stand: Daily Orders**, **Grumpy Lift**, **Homedawn**, **Tiltumi**, **Balancube**, **Scoreband**. Ana sayfadaki "Mystery game" kartı henüz duyurulmamış oyunlar içindir; duyurulmamış bir oyunun adını bu repoya yazmayın (repo herkese açık).

## Dosya Yapısı

Derleme adımı yoktur; dosyalar olduğu gibi yayınlanır.

- [`index.html`](./index.html) — Ana stüdyo sayfası (`01 Our games` · `02 News` · `03 The studio` · `04 Contact`)
- [`terms.html`](./terms.html) — Kullanım Koşulları
- [`prizmic/privacy.html`](./prizmic/privacy.html) — Prizmic gizlilik ve destek
- [`ravel/index.html`](./ravel/index.html) — Ravel oyun sayfası
- [`ravel/privacy.html`](./ravel/privacy.html) · [`ravel/support.html`](./ravel/support.html) · [`ravel/terms.html`](./ravel/terms.html)
- [`coffee-stand/privacy.html`](./coffee-stand/privacy.html) · [`coffee-stand/support.html`](./coffee-stand/support.html)
- [`grumpy-lift/privacy.html`](./grumpy-lift/privacy.html) · [`grumpy-lift/support.html`](./grumpy-lift/support.html)
- [`coffee-stand-daily-orders/privacy.html`](./coffee-stand-daily-orders/privacy.html) · [`coffee-stand-daily-orders/support.html`](./coffee-stand-daily-orders/support.html)
- [`homedawn/privacy.html`](./homedawn/privacy.html) · [`homedawn/support.html`](./homedawn/support.html)
- [`scoreband/privacy.html`](./scoreband/privacy.html) — Scoreband gizlilik politikası
- [`balancube/index.html`](./balancube/index.html) — Balancube oyun sayfası · [`balancube/privacy.html`](./balancube/privacy.html) · [`balancube/support.html`](./balancube/support.html)
- [`assets/site.css`](./assets/site.css) — Tüm sayfaların ortak tasarımı. Renkler dosyanın başındaki `:root` bloğundadır.
- [`assets/home.css`](./assets/home.css) · [`assets/home.js`](./assets/home.js) — Sadece ana sayfa: üst bölümdeki hareketli prizma sahnesi ve tıklanabilir oyun kartları (`.game-linked`)
- [`assets/img/`](./assets/img) — Logo, oyun ikonları ve görseller
- [`assets/fonts/`](./assets/fonts) — Fraunces ve Figtree yazı tipleri (SIL Open Font License)
- [`app-ads.txt`](./app-ads.txt) — Google AdMob yetkili satıcı doğrulama dosyası
- [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) — `main` dalına her `push` yapıldığında dosyaları FTP ile `celikbasstudio.com` sunucusuna yükler

Dil geçişi (EN / TR) ve çeviriler her sayfanın sonundaki `<script>` bloğundadır.

`assets/site.css` değiştiğinde sayfalardaki `site.css?v=N` sürüm numarasını (`home.css` için de aynı) artırın; aksi halde ziyaretçiler eski stili önbellekten görebilir.
