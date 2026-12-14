# PROGRESS — celikbasstudio.com

## 2026-12-14 — Daily Orders gizlilik sayfası 1.0.3 (6)'e göre: günlük hatırlatma, günlük seri, hatırlatma olayları (CANLIDA)

İstek: Daily Orders oturumundan gelen mesaj (sahibin o oturumdaki isteği olarak aktarıldı: "Gizlilik sayfasını celikbasstudio'da güncelle").
1.0.3 henüz mağazaya yüklenmedi.

### Yapılanlar
- **`coffee-stand-daily-orders/privacy.html`** (EN + TR), commit `c5449f1`:
  - Tarih satırı: "Updated: 14 December 2026 (version 1.0.3: daily reminder and daily streak)" / "Güncelleme: 14 Aralık 2026 (1.0.3 sürümü: günlük hatırlatma ve günlük seri)".
  - Ayarlar listesine "günlük hatırlatma" eklendi.
  - Yeni h2 **"Daily reminder and daily streak" / "Günlük hatırlatma ve günlük seri"** ("İlerlemeniz cihazınızda kalır" ile "Analiz" arasında): ilk günlük bulmacadan sonra tek soru, evet denirse işletim sistemi izni; Ayarlar → Günlük hatırlatma; yerel bildirim, push/sunucu/jeton yok; oynanan saat, 09:00–20:00 arası, günde en fazla bir, yalnız sonraki 3 gün, her açılışta yeniden planlanır; seri cihazda takvimden hesaplanır, yeni veri yok.
  - Analiz listesi: günlük bulmaca olayına seri gün sayısı; yeni madde "Günlük hatırlatma (1.0.3'ten itibaren)": açma/kapama + nerede seçildiği, hatırlatmayla açılış, amaç D1/D7; metin, zaman ve izin durumu gönderilmez.
  - Cihaz izinleri: Android 13+ bildirim izni, iOS uyarı/ses/rozet, Android'de yeniden başlatmadan sonra hatırlatmaları koruma (RECEIVE_BOOT_COMPLETED), kesin alarm izni yok.
- Kaynak teyidi (Daily Orders projesi, yalnız okundu, commit `3a0f3db`): `Core/Meta/DailyReminder.cs` (DaysAhead 3, EarliestHour 9, LatestHour 20), `Core/Meta/Analytics.cs` (`reminder_choice`, `reminder_opened`, `daily_completed.streak`), `Editor/ProjectTools.Notifications.cs` (push yetkisi yok, RescheduleOnDeviceRestart, exact alarm yok).
- Meta description ve sayfanın geri kalanı bilerek değiştirilmedi (istek: başka yere dokunma).
- **Düzeltme (aynı gün, Daily Orders cihaz testinden)**: iOS bildirim izni yalnız uyarı + ses (rozet yok) — `LocalReminders.cs` `PresentationOptions = Alert | Sound`, Unity `NotificationCenter.RequestPermission()` izni bundan türetiyor; plist varsayılanı 7 yalnız açılışta otomatik istek içindir ve o kapalı. Sayfada "alerts, sounds and badges" → "alerts and sounds", "uyarı, ses ve rozet" → "uyarı ve ses". Sahibin onayıyla canlıya alındı (`f727fd4`, deploy `57c9333` ✅; canlı `privacy.html` repo ile bayt bayt aynı, canlıda "on iOS, alerts and sounds" / "iOS'ta uyarı ve ses"). Daily Orders 1.0.3 testi bilgisayarda ve Mi 9T'de geçti; sayfadaki diğer iddialar cihazda doğrulandı, başka sayfa değişikliği gerekmiyor.

### Doğrulama
- HTML etiket dengesi ✅; yerel önizleme: TR/EN'de yeni h2 doğru yerde, taşma yok ✅.
- Kullanıcı bu oturumda "Evet, canlıya al" dedi → push; `a578512` deploy'u success; canlı `privacy.html` ve `PROGRESS.md` repo ile birebir aynı (`cmp`) ✅. Canlıda tarih satırları ve iki yeni h2 görüldü. Daily Orders oturumuna hash + canlı satırlar bildirildi.

### Açık
- 1.0.3 telefonda denenmedi; davranış farklı çıkarsa sayfa yeniden güncellenir.

## 2026-12-13 — Daily Orders gizlilik sayfası 1.0.2 (5)'e göre: bölgeye göre izin, Ayarlar anahtarı, teklif + performans olayları (CANLIDA)

İstek (kullanıcı): "Coffee Stand Daily Orders'ın gizlilik politikası sayfasını sitede 1.0.2 (5) sürümüne göre güncelle…
Doğru bilgiyi … projenin kodundan ve PROGRESS kaydından teyit et." 1.0.2 (5) iki mağazada incelemede; Play yönetilen
yayınlama kapalı olduğu için onaylanınca kendiliğinden yayına çıkar, sayfanın ondan önce canlı olması gerekiyordu.

### Kaynak (salt okuma, Daily Orders projesi)
- `PROGRESS.md` blokları: "2026-12-11 — Oyuncu ölçümü…" (bölüm "Gizlilik politikası (celikbasstudio oturumunun işi)") ve
  "v1.0.2 (5) — iki mağazada incelemeye gönderildi…" (Açık maddesi). Commit `2f2880e`.
- Kodla teyit: `Assets/CoffeeStand/Core/Meta/AnalyticsConsent.cs` (bölge listesi; kod okunamazsa da sorulur; cevapsız =
  bölgede kapalı, dışında açık), `Runtime/GameApp.cs` `ApplyAnalyticsChoice` (Apple Ads yalnız izinle),
  `Runtime/Analytics/AppleAdsAttribution.cs` (kurulum başına bir kez, toplama kapalıysa çalışmaz),
  `Runtime/Analytics/FirebaseAnalyticsSink.cs` (`SetPlayerAllows`: kapatınca `SetAnalyticsCollectionEnabled(false)` +
  `ResetAnalyticsData`; reklam consent türleri hep Denied), `Core/Meta/Analytics.cs` (`full_game_offer_shown` +
  `store_state`, `app_performance` + `load_ms/fps_median/fps_low/memory_gb`, `level_started.retry`),
  `Content/Localization/en.json` + `tr.json` (Ayarlar kartı adı "Play statistics" / "Oyun istatistikleri").

### Yapılanlar
- `coffee-stand-daily-orders/privacy.html` (EN+TR):
  - Sürüm cümlesi: iOS 1.0.0'da Firebase yok; 1.0.1'de varsayılan açık, soru/anahtar yok; 1.0.2'den itibaren iki
    platformda tercih oyuncuda.
  - Amaç: bırakma noktası, bölüm iyileştirme, cihazlarda performans, reklam kampanyası ölçümü.
  - Liste: `retry` bilgisi, yeni teklif olayı (açılış başına en fazla bir kez, mağaza bağlantı durumu), yeni performans
    olayı (açılış süresi, olağan/en düşük kare hızı, GB cinsinden bellek sınıfı), Firebase'in otomatik uygulama içi satın
    alma kaydı (ürün/fiyat/para birimi; ödeme bilgisi yok — mağaza beyanlarındaki "Purchase history" ile tutarlılık için
    eklendi), kimliğin oyun istatistikleri kapatılınca da değiştiği, Apple Ads'in yalnız izinle ve kurulum başına bir kez
    çalıştığı.
  - Yeni bölüm **"Your choice: Play statistics" / "Tercihiniz: Oyun istatistikleri"** (ölçüm paragrafından sonra):
    AB + AEA (İzlanda, Lihtenştayn, Norveç) + Birleşik Krallık + İsviçre'de ilk açılış sorusu, cevaba kadar hiçbir şey
    gitmez, cevapsız kapatma = kapalı + sonraki açılışta yine sorulur, bölge okunamazsa da sorulur; ülke kodlarının
    kaynağı (iOS App Store ülkesi, Android SIM/şebeke, dil bölgesi) ve cihazdan çıkmadığı; diğer ülkelerde varsayılan
    açık; her yerde Ayarlar → Oyun istatistikleri, kapatınca bekleyen olaylar atılır + Firebase cihaz verisi sıfırlanır;
    test/inceleme kurulumları göndermez; 1.0.1'den güncellemede tercihi uygulamadan önceki birkaç saniyelik açılış kaydı.
    Karar: bu son madde projenin PROGRESS'inde "bilinçli kompromis" olarak yazılı; gizlemek yerine açıkça yazıldı.
  - "Oyunu kaldırmak tüm veri toplamayı durdurur" → "istatistikleri kapatmak veya oyunu kaldırmak…".
  - Cihaz izinleri: Firebase'in eklediği `WAKE_LOCK` ve Google Play Install Referrer bağlantısı.
  - Tarih: "Updated: 13 December 2026 (version 1.0.2: Play statistics choice)" / "Güncelleme: 13 Aralık 2026 (1.0.2
    sürümü: oyun istatistikleri tercihi)". Meta açıklama (etiket + JS `descriptions`) "optional play statistics".
- `coffee-stand-daily-orders/support.html`: ölçümden söz etmiyor, çelişki yok; değiştirilmedi.

### Doğrulama
- HTML etiket dengesi betikle ✅. Yerel önizleme (`.claude/launch.json` "site"): EN ve TR bölümleri, başlık/meta
  açıklama dile göre değişiyor; 375 px'te yatay taşma yok.
- Yayın işi başarılı; canlı `coffee-stand-daily-orders/privacy.html` ve `PROGRESS.md` depodakiyle `cmp` ile birebir aynı.

### Commit'ler
- `dd33755` — Describe the Daily Orders 1.0.2 play statistics choice in the privacy policy
- `9a32a28` — Record the Daily Orders 1.0.2 privacy update in PROGRESS

### Açık
- Daily Orders oturumuna haber verilmedi (bu iş doğrudan kullanıcıdan geldi). Oradaki "Gizlilik politikası sayfası"
  açık maddesi kapandı sayılabilir.
- Sayfa cihazda doğrulanmış davranışı değil kodu anlatıyor: Daily Orders projesinde DebugView/AB izin sorusu cihaz
  kontrolü hâlâ açık. Cihazda farklı çıkarsa sayfa yeniden güncellenmeli.

## 2026-12-13 — Oyun durumları: Grumpy Lift Google Play'de, Tiltumi App Store'da (CANLIDA)

İstek (kullanıcı): "balancube hariç bütün oyunların durumlarına bak ve siteyi güncelle".

### Mağaza kontrolü (2026-12-13)
- App Store: iTunes lookup, geliştirici `artistId 1896724271`, US + TR mağaza → 6 uygulama: Prizmic (6797022970),
  Ravel (6826682721), The Coffee Stand (6770208331), Daily Orders (6830947712), Grumpy Lift (6837496098) ve **yeni
  Tiltumi: Cargo Truck Physics (6843501663, `com.celikbasstudio.tiltumi`, çıkış 2026-12-06, ücretsiz + tek IAP)**.
  Homedawn (`com.celikbasstudio.homedawn`) App Store'da yok.
- Google Play: ayrıntı sayfaları (`details?id=`) → 200: `com.prizmic.game`, `com.celikbasstudio.ravel`,
  `com.ilker.coffeestand`, `com.celikbasstudio.dailyorders` ve **yeni `com.grumpy.lift`** ("Grumpy Lift: Elevator Puzzle -
  Apps on Google Play"); 404: `com.celikbasstudio.tiltumi`, `com.celikbasstudio.homedawn`. Paket adları projelerin
  `ProjectSettings.asset` dosyalarından okundu. (Eski geliştirici sayfası adresi `developer?id=Celikbas+Studio` 404 verdi.)

### Yapılanlar ([index.html](index.html))
- **Grumpy Lift**: etiket "On the App Store" → `iOS / Android`; mağaza satırına Google Play bağlantısı (`grumpy-play`).
- **Tiltumi**: etiket "Coming soon" → `appStoreStatus` ("On the App Store / App Store’da"); açıklamanın altına App Store
  satırı (`tiltumi-ios`); karta `game-linked` eklendi (destek/gizlilik sayfaları 2026-12-06'dan beri var, kartın tamamı
  artık destek sayfasına gidiyor). **Hata düzeltmesi:** kartın `.game-meta` satırının sonunda yanlışlıkla kalmış
  `<span lang="en">iOS / Android</span>` silindi.
- **Haberler**: en üste "6 December 2026 — Tiltumi is out on the App Store" (`#news-tiltumi-release`, TR `news4*`, bağlantı
  `news1Link`'i yeniden kullanır). Metin mağaza açıklamasından: 100 seviye, ilk 10 ücretsiz, tek satın alma, reklam/abonelik yok.
- Değişmeyenler: Prizmic, Ravel, The Coffee Stand, Daily Orders zaten doğruydu; Homedawn "Coming soon"; Balancube'e istek
  gereği dokunulmadı.
- **Bilerek bırakılan:** Grumpy Lift ve Daily Orders'ın eski (tarihli) haberlerindeki "Android sürümü yolda" cümleleri
  yazıldıkları güne ait kayıt olarak kaldı; Grumpy Lift'in Play çıkışı için haber eklenmedi (çıkış tarihi bilinmiyor).

### Doğrulama
- HTML ayrıştırma temiz. Yerel önizleme 1024 px: yan yana kartların alt satırı aynı yükseklikte (Grumpy/Homedawn 3029,
  Tiltumi/Balancube 3685); `tiltumi-ios`, `tiltumi-privacy`, `grumpy-ios`, `grumpy-play` tıklanıyor; Tiltumi açıklamasına
  tıklamak destek bağlantısına düşüyor; 4 haber, ilki Tiltumi. 375 px'te yatay taşma yok.
- Canlı: FTP koşusundan sonra `index.html` bilgisayardakiyle birebir aynı.

### Açık
- Tiltumi ve Homedawn Google Play'de herkese açılınca etiketi `iOS / Android` yap, Play bağlantısını ekle; Homedawn App
  Store'a çıkınca etiket + bağlantı + haber.

## 2026-12-12 — Grumpy Lift destek SSS: veri silme + internet cevabı (CANLIDA)

İstek: Grumpy Lift oturumu (gizlilik sayfasından sonra, aynı "hepsini hallet" kapsamında). Canlıya alma onayı sahipten
doğrudan bu oturumda alındı.

### Yapılanlar
- **[grumpy-lift/support.html](grumpy-lift/support.html)**, EN + TR:
  - "How do I delete my data? / Verilerimi nasıl silerim?": "geliştirici hakkında hiç veri tutmuyor, talep gerekmez" cümlesi
    kalktı. Yerine: Ayarlar → Kullanım verisi açıkken Firebase'e anonim kullanım istatistikleri gider; kişiye değil rastgele
    uygulama kimliğine bağlı, 14 ay sonra silinir; ayarı kapatmak gönderimi durdurur, uygulamayı silmek kimliği sıfırlar;
    geliştirici kişiyle eşleştiremediği için tek tek silme talebi karşılanamaz; sorular için e-posta (`mailto:`). Gizlilik
    politikası bağlantısı aynen kaldı.
  - **İstekte yoktu, aynı nedenle düzeltildi:** "Does the game need an internet connection? / Oyun internet bağlantısı
    istiyor mu?" cevabındaki "internete yalnız App Store/Google Play çıkar" cümlesi gizlilik sayfasıyla çelişiyordu; artık
    Kullanım verisi açıkken bağlantı olduğunda istatistiklerin de gönderildiğini söylüyor.

### Doğrulama
- HTML ayrıştırma temiz, eski cümleler dosyada yok; yerel önizlemede EN/TR cevaplar ve iki bağlantı (mailto + gizlilik)
  doğru, 375 px'te taşma yok. Canlı `support.html` bilgisayardakiyle birebir aynı.

## 2026-12-12 — Grumpy Lift gizlilik sayfası: Android kullanım istatistikleri (CANLIDA)

İstek: Grumpy Lift oturumu (sahibin "hepsini hallet" talimatıyla) Android 1.3.0 (11) Firebase Analytics'e geçtiği için
gizlilik sayfasının güncellenmesini istedi; Play Veri güvenliği formu bu sayfa güncellenince doldurulacak. Canlıya alma
onayı sahipten doğrudan bu oturumda alındı ("Evet, canlıya al").

### Yapılanlar
- **[grumpy-lift/privacy.html](grumpy-lift/privacy.html)**: kaynak = `Grumpy Lift/docs/store/privacy-policy.md` v3 (2026-12-11,
  onaylı EN+TR). Sayfanın yapısı/stili korunarak kısa özet ile 1 (toplanan veriler), 4 (internet), 5 (üçüncü taraf),
  7 (çocuklar), 8 (haklar) bölümleri v3'e göre yeniden yazıldı; 2, 3, 6, 9, 10 aynen kaldı.
  - Kalkanlar: "Android sürümü oynanış analizi göndermez", "Android'de oyun internet izni bile istemez", "yalnızca iOS".
  - Eklenenler: iOS + Android 1.3.0'dan itibaren aynı Firebase olayları (seviye başla/bitir/kaybet, ipucu, yeniden başlat/
    devam, satın alma ekranı ve satın alma durumları, oturum başına açılış süresi + ortalama kare hızı); varsayılan açık,
    AB/AEA + İngiltere + İsviçre'de ilk açılışta izin sorusu ve izne kadar hiç gönderim yok; Ayarlar → Kullanım verisi ile
    kapatma; 1.3.0 öncesi Android hiçbir şey toplamaz; reklam kimliği (IDFA / Android Reklam Kimliği) yok, izleme yok,
    kişiye bağlı değil; Firebase olay verisi en fazla 14 ay; GDPR/KVKK cümlesi; Firebase gizlilik bağlantısı.
  - **Kaynakta olmayan tek ekleme:** "IP adresi yalnız ülkeyi çıkarmak için kullanılır, saklanmaz" (istekteki özet + genel
    ölçüm kuralı "IP saklanmaz"; Google Analytics IP'yi kaydetmez).
  - Kaynaktaki `[VERIFY: backup behaviour]` notları sayfaya alınmadı (yedek cümlesi önceki gibi "dahil olabilir").
  - Tarih satırı "Updated: 12 December 2026 (Android usage statistics)" / "Güncelleme: 12 Aralık 2026 (Android kullanım
    istatistikleri)"; meta açıklaması hem etikette hem `descriptions` nesnesinde güncellendi.

### Doğrulama
- HTML ayrıştırma temiz; eski "iOS only / internet izni / does not send gameplay" ifadeleri dosyada yok.
- Yerel önizleme (8765): EN ve TR'de 10 başlık, tarih satırları ve meta açıklaması doğru; 375 px'te yatay taşma yok.
- Canlı: FTP koşusundan sonra canlı `privacy.html` bilgisayardakiyle birebir aynı.

### Açık
- Android 1.3.0 (11) yayını 2027-01-19 planlı; Play Veri güvenliği formu Grumpy Lift oturumunda.
- Kaynakta yedekleme davranışı (`allowBackup`, iOS Documents) hâlâ doğrulanmadı; doğrulanınca 2. bölüm sıkılaştırılabilir.

## 2026-12-07 — Daily Orders gizlilik sayfasına Firebase analiz bölümü (CANLIDA)

İstek: Coffee Stand: Daily Orders oturumu (sahip orada "latino ispanyolcası ve brezilya portekizcesini de ekle ve bittikten
sonra direk yükle marketlere" dedi) Firebase Analytics'li **1.0.1 (3)** sürümünü iki mağazaya yüklüyor; yayın kapısı bu sayfa.
Canlıya alma onayı sahipten doğrudan bu oturumda alındı ("Evet, canlıya al").

### Yapılanlar
- **`feature/daily-orders-privacy-firebase`** (`b67e508`, `8029b2f`, 27 Kasım'da hazırlanmıştı) `main`'e birleştirildi
  (çakışma yok, tek dosya): [coffee-stand-daily-orders/privacy.html](coffee-stand-daily-orders/privacy.html) EN+TR
  "Analytics / Analiz (Google Analytics for Firebase)" bölümü; içerik için bkz. aşağıdaki 2026-11-27 bloğu.
- "Updated" tarihi istek üzerine **6 December 2026 / 6 Aralık 2026** yapıldı (birleştirme 7 Aralık gecesine sarktı; Daily
  Orders oturumu 6 Aralık istedi, mağaza gönderimi de o gün başladı).
- Brezilya Portekizcesi / Latin Amerika İspanyolcası gizlilik çevirisi **eklenmedi**: istekte "EN yeterli" denildi; sayfa EN+TR.

### Doğrulama
- Yerel önizleme (8765): EN ve TR'de 3. başlık "Analytics / Analiz (Google Analytics for Firebase)", meta tarih satırları
  6 Aralık, yatay taşma yok, HTML ayrıştırma temiz, sayfada 12 "firebase" geçişi.
- Canlı: FTP koşusundan sonra canlı `privacy.html` bilgisayardakiyle birebir aynı ve "Google Analytics for Firebase" içeriyor.

### Açık
- Daily Orders 1.0.1 (3) mağaza onayları Daily Orders oturumunda takip ediliyor; bu sitede başka iş yok.

## 2026-12-06 — Tiltumi gizlilik + destek sayfaları (CANLIDA: `582efa6`)

İstek (Tiltumi release oturumundan, sahip onayıyla "Evet, yayınla"): mağaza kayıtlarının gösterdiği
`https://celikbasstudio.com/tiltumi/privacy.html` ve `support.html` 404 idi; Google Play App content adımı gizlilik URL'si istiyor.

### Yapılanlar
- **[tiltumi/privacy.html](tiltumi/privacy.html)**: metin `Tiltumi/store/privacy-page.md`'den (EN + TR), anlam değişmedi:
  ilerleme/ayarlar yalnız cihazda, hesap yok, reklam/takip yok; tam oyun tek seferlik IAP, **Unity In-App Purchasing**
  satın alma/geri yüklemede satın alma bilgisi + teknik cihaz bilgisini (kurulum kimliği, model, OS, dil, iOS'ta IDFV) Unity'ye
  gönderir (Unity gizlilik bağlantısı var); 13 yaş altına yönelik değil. Taslaktaki iki boşluk dolduruldu: iletişim =
  sitenin her yerdeki e-postası; yürürlük tarihi "yayın tarihi" yerine somut **6 Aralık 2026** (Grumpy Lift sayfaları gibi).
- **[tiltumi/support.html](tiltumi/support.html)**: Grumpy Lift destek sayfası uyarlandı. Gerçekler oyunun kendi
  yerelleştirmesinden alındı: geri yükleme **Ayarlar → Satın alımları geri yükle** (`ui.settings`, `store.restore`), "yeni
  kurulumda geri yükleme için bir kez bağlantı gerekir" (`store.restore.failed`), dil Ayarlar'dan. 100 bölüm, 1–10 ücretsiz,
  tek satın alma "Tam oyun" hepsini açar, abonelik/reklam yok, internet/hesap gerekmez, yedi dil. Grumpy'deki ipucu/geri alma,
  "kilit ekranında da geri yükleme" ve "cihaz yedeğinden ilerleme dönebilir" maddeleri Tiltumi için doğrulanmadığından alınmadı.
- Şablon Grumpy Lift sayfalarıyla birebir (başlık, EN/TR geçişi, `site.css?v=6`, altbilgi, Kullanım koşulları bağlantısı);
  yeni CSS/JS yok. **Adres yok** (örnek sayfalarda da yoktu; sahip kuralı).
- [index.html](index.html) Tiltumi kartı: Homedawn kalıbıyla Destek + Gizlilik bağlantıları; durum **"Coming soon / Yakında"**
  kaldı, mağaza bağlantısı yok. İletişim bölümündeki destek listesine Tiltumi eklenmedi (Grumpy de orada yok; istenmedi).
- Not: commit, paylaşılan checkout'a dokunmadan geçici index ile `origin/main` üzerine kuruldu (aynı klasörde başka oturum
  çalışıyordu). İlk denemede eski `index.html` tabanı yüzünden yanlış commit oluştu; push edilmeden atıldı.

### Doğrulama
- Canlı: iki URL `curl -sI` → 200, içerik geldi; ikinci denemede (~40 sn) 200; başlık ve içerik doğru. Tarayıcı: TR destek sayfası ve ana sayfa kartı ("Yakında" + Destek/Gizlilik) doğru.

### Açık
- Tiltumi yayına çıkınca: kart durumunu "iOS / Android"a çevir, mağaza bağlantılarını ekle; gerekirse İletişim listesine
  Tiltumi destek/gizlilik ekle. Gizlilik metni değişirse (ör. analytics eklenirse) sayfayı ve tarihi güncelle.

## 2026-12-06 — Ravel, Prizmic, Daily Orders "iOS / Android" + 5 karta mağaza bağlantıları (CANLIDA)

İstek: "Ravel ve Prizmic zaten yayında ki markette de. Bunları da düzelt." + "Coffee stand Daily Orders'da yayında şu anda. Onu da ekle."
+ "Oyunların mağaza bağlantılarını da ekle. daha başka bir şey kalmadı, direk yayına al."

### Yapılanlar
- Mağaza kontrolü (2026-12-06): App Store'da Ravel `id6826682721` (12 Kasım 2026), Prizmic `id6797022970`; Google Play'de
  `com.celikbasstudio.ravel` ve `com.prizmic.game`, geliştirici İlker İbrahim Çelikbaş. İkisi de iki mağazada herkese açık.
  Daily Orders: App Store `id6830947712` (1.0.0) + Google Play `com.celikbasstudio.dailyorders` herkese açık.
- Daily Orders etiketi "On the App Store" → `iOS / Android`. `appStoreStatus` anahtarı Grumpy Lift için kalıyor (yalnız iOS).
  27 Kasım haberindeki "App Store'da" metni tarihî kayıt, değiştirilmedi.
- Google Play geliştirici sayfası (2026-12-06) herkese açık tam 4 uygulama listeliyor: The Coffee Stand (`com.ilker.coffeestand`),
  Daily Orders, Ravel, Prizmic. Grumpy Lift (`com.grumpy.lift`), Homedawn (`com.celikbasstudio.homedawn`), Tiltumi ve Balancube
  Play'de 404 (herkese açık değil, kapalı test olabilir) → kartları değişmedi. Biri Play'de açılınca etiketini güncelle.
- [index.html](index.html): Ravel etiketi "Coming soon/Yakında", Prizmic "Mobile/Mobil" idi → ikisi de The Coffee Stand gibi
  `<span lang="en">iOS / Android</span>` (iki mağazada olan oyunun kalıbı; Daily Orders/Grumpy yalnız iOS → "On the App
  Store"). Kullanılmayan TR anahtarları `prizmicStatus`, `ravelStatus` silindi.
- **Mağaza bağlantıları** ([index.html](index.html), [assets/home.css](assets/home.css), `home.css?v=3`): açıklamanın altına
  `.game-stores` satırı, `text-link` "App Store" / "Google Play" (`lang="en"`, çeviri yok, özel ad), adı `aria-labelledby`
  "oyun adı + mağaza". Prizmic, Ravel, The Coffee Stand, Daily Orders → ikisi; Grumpy Lift → yalnız App Store. Adresler:
  `https://apps.apple.com/app/id<ID>` (Haberler'deki kalıp) ve `https://play.google.com/store/apps/details?id=<paket>`.
  Karar: satır önce `.game-meta` içindeydi → Grumpy/Homedawn yan yana çizgileri 48 px kaydı; açıklamanın altına alındı ve
  `.game-stores+.game-meta` site.css'teki `.game-description+.game-meta` çizgisini kopyalıyor (site.css'e dokunmamak için).
- Bilerek yapılmadı: Ravel/Prizmic çıkış haberi; Ravel oyun sayfasına mağaza bağlantısı.

### Doğrulama
- Tarayıcı (yerel 8765): etiketler EN/TR "iOS / Android". 1280 px'te her çiftin `.game-meta` üstü aynı, hepsi 57 px; 20 bağlantının
  hepsi merkezinden tıklanıyor ve ≥44 px (375 px'te de). 9 mağaza adresi 200.

### Açık
- Grumpy Lift/Homedawn/Tiltumi/Balancube Play'de açılınca etiket + Google Play bağlantısı ekle.

## 2026-12-06 — README Balancube'e göre; İletişim'e Homedawn destek/gizlilik (CANLIDA: PR #16, `8d82f16`)

İstek: yeniden başlatmadan sonra "duran bütün işleri devam ettir" (onaya bağlı olmayan açık işler). Push/merge/yayın
onayı yoktu; kullanıcı sonra "Evet, canlıya al" dedi → PR #16 birleşti (`8d82f16`), push deploy run 47575261751 başarılı.

### Yapılanlar
- [README.md](README.md): oyun listesine Balancube eklendi, "Yakında" ibaresi kalktı. Eski "gizli oyunun adını yazma"
  notu genelleştirildi: Mystery kartı duyurulmamış oyunlar için, duyurulmamış adlar repoya yazılmaz. Dosya listesine
  `homedawn/` ve `balancube/` sayfaları eklendi. `home.css` satırına kart davranışı yazıldı, `?v=N` kuralına `home.css` eklendi.
- [index.html](index.html) İletişim → Destek kutusu: Daily Orders'tan sonra "Homedawn support / privacy" (aynı
  `text-link` + `#en` + `data-localized-href` kalıbı), TR anahtarları `homedawnSupport` "Homedawn destek",
  `homedawnPrivacy` "Homedawn gizlilik".
- Karar: **footer'a dokunulmadı.** Footer yalnız Coffee Stand + Kullanım Koşulları taşıyor (tek oyun); Homedawn'u eklemek
  oradaki seçimi keyfileştirir. Footer'a hangi oyunların gireceği istenirse ayrıca karar.

### Doğrulama
- Tarayıcı (yerel `python3 -m http.server 8765`, `.claude/launch.json` "site"): Destek kutusunda 6 bağlantı, EN'de `#en`,
  TR'de "Homedawn destek/gizlilik" + `#tr`; `homedawn/support.html|privacy.html` 200. Masaüstü ve 375 px ekran görüntüsü:
  bağlantılar diğerleri gibi sarıyor. Ayrı kontrol ajanı çalıştırılmadı (mevcut iki bağlantının birebir kopyası).

### Açık
- **Canlı** (2026-12-06): `index.html` ve `PROGRESS.md` repo ile bayt bayt aynı; `homedawn/support.html|privacy.html` 200.
  `README.md` canlıda 404 — doğru: `deploy.yml` README'yi `exclude` ile yüklemiyor.
- PR #15 notu düzeltmesi: o birleşmenin push deploy'u gecikmeli de olsa çalışmış (run 47241799830, 4 dk 48 sn); elle
  tetikleme gereksizdi. Birleşmeden sonra deploy görünmezse önce birkaç dakika bekle.
- Bu canlı notu yalnız yerel `main`'de commit'li, push edilmedi (yalnız not için yeniden yükleme yapmamak için).
- Kullanıcı kuralı (2026-12-06): "Hiçbir şeyi GitHub'a refere etme" + "Her şey kendi sitemizde olacak". Sitede yayınlanan
  dosyalarda GitHub linki yok (bu dosyadaki iki PR linki düz metne çevrildi; yazı tipi lisans metinleri yasal atıf olduğu
  için istisna). Kullanıcıya yazarken PR linki/numarası, "GitHub'da" denmez; "siteye yüklendi / canlıda" denir.
- İletişim'de Grumpy Lift ve Balancube destek/gizlilik bağlantıları da yok; istenirse aynı kalıpla eklenir.
- `balancube/support.html` `site.css` düzenine alınabilir; `.game-mystery-paired` kuralları kullanılmıyor.

## 2026-12-04 — Bütün oyun kartları Balancube kalıbında: kartın tamamı tıklanır; Balancube git'e girdi (CANLIDA: PR #15, `cfb1b20`)

İstek: "sitede balancube kısmına bak ve bütün oyun başlıklarını aynı davranış kalıbına getir."

### Durum (önemli)
- **Balancube başka bir oturum tarafından eklendi ve FTP ile doğrudan canlıya kondu, git'e girmedi** (canlı
  `index.html` = yerel çalışma ağacı, 30 Kasım). `index.html` içindeki Balancube kartı/TR metinleri/"Eight" sayıları +
  `balancube/` klasörü (index, privacy, support, görseller) PR #15 ile git'e girdi; canlıyla bayt bayt aynıydı. Gizli oyunun
  adı artık herkese açık **Balancube**; eski
  "adını repoya yazma" kuralı bu adla geçersiz (README'deki not güncellenmedi).
- `balancube/support.html` diğer destek sayfalarından farklı: `site.css` kullanmayan sade sayfa (Balancube oturumunun işi).

### Yapılanlar
- **Kart davranışı**: Balancube kartındaki satır içi `<style>` (`#balancube` stretched link + `:focus-within` çerçeve)
  genel kurala çevrildi ve [assets/home.css](assets/home.css) sonuna taşındı (`.game-linked`, `.card-link::after{inset:0}`,
  diğer `.text-link`'ler `position:relative;z-index:1`, `:focus-within` 3px `--accent-ink`). `home.css` yalnız ana sayfanın,
  o yüzden `site.css`/diğer 14 sayfaya dokunulmadı; `home.css?v=2`.
- [index.html](index.html): 7 kart `game-linked` + bir `card-link`: Prizmic → privacy, Ravel → oyun sayfası (artık
  `#en` + `data-localized-href`, Türkçe seçimi taşınıyor), Coffee/Daily/Grumpy/Homedawn → Support (Privacy tıklanabilir kalır),
  Balancube → oyun sayfası. Her kart bağlantısının adı `aria-labelledby` ile "oyun adı + bağlantı metni".
- Homedawn kartına diğerleri gibi Support/Privacy eklendi (sayfalar PR #12'den beri vardı, karttan bağlanmıyordu). Karar:
  alttaki "iOS / Android" yazısı kalktı; Ravel/Daily/Grumpy de platform yazmıyor.
- Balancube'ün `.index-link`'ine diğerleri gibi aşağı ok, "Explore the game" bağlantısına Ravel'deki sağ ok eklendi.
- Tiltumi, Mystery ve "coming" kartları bağlantısız: gidecekleri sayfa yok.

### Doğrulama
- Tarayıcı (yerel `python3 -m http.server 8780`): her kartın açıklama ve görsel alanı doğru adrese gidiyor, Privacy kendi
  sayfasına; Tiltumi/Mystery tıklanmıyor. `.game-meta` yüksekliği 768–1280 px'te hepsinde 57 px; 375 px'te bağlantılı
  kartların hepsinde aynı 84 px (sarma eşit).
- Bağımsız kontrol ajanı: önce içine hata konmuş bir kopyada hatayı buldu, sonra asıl değişikliği kontrol etti. Bulduğu tek
  fark Homedawn platform yazısıydı (bilinçli bırakıldı); Ravel dil eki düzeltildi.

- **Canlı** (`https://celikbasstudio.com`, 2026-12-04): `index.html` ve `home.css` repo ile bayt bayt aynı; tarayıcıda 7
  kartın hepsi doğru sayfaya gidiyor; `balancube/`, `balancube/support.html`, `homedawn/support.html|privacy.html` 200.
- **Dikkat:** PR #15 birleşince `push` tetiklemesi deploy başlatmadı (3+ dk beklendi). Elle
  `gh workflow run deploy.yml --ref main` → run 47240461879 başarılı (1 dk 15 sn). Tekrar olursa aynısını yap.

### Açık
- ~~README Balancube notu~~ ve ~~İletişim'de Homedawn~~ → 2026-12-06 bloğunda yapıldı (yerel dal).
- `balancube/support.html` diğer oyunlarınki gibi `site.css` düzenine alınabilir (Balancube oturumuyla).
- `site.css` içindeki `.game-mystery-paired` kuralları artık kullanılmıyor (Mystery 8 kartla tam genişlikte).

## 2026-11-27 — Daily Orders "App Store’da" + çıkış haberi; Firebase gizlilik metni ayrı dalda (kart+haber CANLIDA: PR #14, `4547e78`; Firebase dalı bekliyor)

İstek: Coffee Stand: Daily Orders oturumu (`local_ba91f4c7…`, sahip onaylı) iki düzeltme gönderdi. Push/merge için sahibe
sorulacak; Firebase metni 1.0.0 (3) onaylanana kadar `main`'e girmez.

### Yapılanlar
- **Dal `feature/daily-orders-live`** (`9e458ca` + bu PROGRESS commit'i), `main`'den: `index.html`
  - Daily Orders kartı "Coming soon" → **"On the App Store / App Store’da"**. Ortak yeni anahtar `appStoreStatus`; Grumpy
    Lift'in `grumpyStatus`'u da buna taşındı. Karar: `dailyStatus` metnini değiştirmek Homedawn/Tiltumi/Mystery/"coming"
    kartlarını da "yayında" yapardı (hepsi bu anahtarı paylaşıyor), o yüzden ayrı anahtar.
  - Karta App Store bağlantısı **eklenmedi**: Grumpy Lift'te üçüncü bağlantı ~1000–1050 px'te alt satırı kaydırıp sırayı
    uzatmıştı (2026-11-22 kararı); yayındaki kartların biçimi = durum hapı + Haberler'de bağlantı.
  - Haberler'e 3. madde: **6 Kasım 2026 — Coffee Stand: Daily Orders App Store’da** (`#news-daily-release`, bağlantı
    `https://apps.apple.com/app/id6830947712`, `news1Link` anahtarını yeniden kullanır; TR `news3*`). Tarih iTunes lookup'tan
    (`releaseDate 2026-11-06T08:00Z`, US + TR mağazada); istekte "7 Kasım" yazıyordu, Apple kaydı esas alındı. Play
    bağlantısı yok (kapalı test). Haberler 3 madde → son kart solda tek (kabul edilmişti).
- **Dal `feature/daily-orders-privacy-firebase`** (`b67e508`, `8029b2f`), `main`'den, **`main`'e birleştirme**:
  `coffee-stand-daily-orders/privacy.html` — EN+TR "Analytics / Analiz (Google Analytics for Firebase)" bölümü (Satın alma'dan
  önce), "analiz hizmeti yok" cümleleri düzeltildi, Android izin cümlesine analiz eklendi, bölüm başlığı "Your progress stays
  on your device / İlerlemeniz cihazınızda kalır", "Updated: 27 November 2026 (analytics)", meta açıklaması (etiket +
  `descriptions` nesnesi). Kaynak: `coffee-stand-daily-orders` deposu `docs/store/site/.../privacy.html`; yalnız Firebase
  kısmı alındı, canlı sayfanın yapısına ve TR "siz" diline uyarlandı.

### Doğrulama
- Yerel (`python3 -m http.server 8780`), yerleşik tarayıcı 1024 px EN/TR: durum hapları Daily Orders + Grumpy "APP STORE’DA",
  diğerleri "YAKINDA"; 8 kart alt satırı 57 px; gizlilik sayfası EN/TR başlık, meta, iki Firebase bölümü, konsol hatası yok.
- Bağımsız kontrol ajanı: kod hatası yok; TR anahtarları tam, `grumpyStatus` kalmadı, bağlantılar doğru oyuna gidiyor,
  EN/TR Firebase içeriği eşit, HTML dengeli. İki metin önerisi (bölüm başlığı, `?hl=tr` tutarlılığı) uygulandı.

### Açık
- ~~`feature/daily-orders-live`~~ ✅ 2026-11-27: sahip "Canlıya al" → PR #14, merge `4547e78`, FTP koşusu başarılı; canlı HTML'de iki `appStoreStatus` hapı + `#news-daily-release` + `id6830947712` görüldü.
- ~~`feature/daily-orders-privacy-firebase`~~ ✅ 2026-12-07 canlıda (yukarıdaki blok). Eski not: Daily Orders 1.0.0 (3) yayını onaylanınca `main`'e (gerekirse önce `main`'e
  rebase) ve "Updated" tarihini birleştirme gününe çek. O sürüm mağazaya bu sayfa canlı olmadan çıkmamalı.
- graphify dosyaları (`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.codex/`, `.gitignore`, `.gitattributes`) hâlâ bilerek
  commit'siz (FTP her dosyayı yayınlıyor).

## 2026-11-22 — Ana sayfaya "Haberler" bölümü + Grumpy Lift "App Store’da"; CANLIDA

Kullanıcı: "Yapılan güncelleme diğer haberler için de websitesine bir bölüm aç." Yorum: ana sayfada kalıcı bir haber
bölümü; ilk haberler 20 Kasım güncellemesi (yeni oyunlar) ve doğrulanmış bir çıkış haberi.

### Yapılanlar
- **`index.html` `#news` bölümü** (oyunlar ile stüdyo arasında, "02 / News · Haberler"): `section-head` deseni (#games gibi),
  2 sütunlu `.news-list`, kartlar `.news-item` (tarih `<time datetime>` + etiket hapı + h3 + metin + bağlantı), en yeni üstte.
  1) **20 Kasım 2026 — Grumpy Lift App Store'da** (Çıkış): bağlantı `https://apps.apple.com/app/id6837496098`.
  Doğrulama kaynağı: iTunes lookup API (`releaseDate 2026-11-20T08:00Z`, sürüm 1.0.1, US ve TR mağazasında var) +
  Grumpy Lift `PROGRESS.md` v0.44. Metin: ilk 10 seviye ücretsiz, tek seferlik tam sürüm, reklam/abonelik yok,
  "Android sürümü yolda" (Play'de kapalı test, herkese açık değil). 2) **20 Kasım 2026 — Koleksiyona üç yeni oyun katıldı**
  (Stüdyo): `#grumpy-lift`'e gider; gizli oyun adı verilmeden anılıyor.
  Homedawn haberi bilerek YOK: iOS henüz mağazada değil (lookup boş), Android yalnız kapalı test.
- **Menü**: "News / Haberler" bağlantısı (#news). Bölüm numaraları: stüdyo 02→03, iletişim 03→04 (EN HTML + TR betik).
- **Grumpy Lift kartı**: durum hapı `grumpyStatus` "On the App Store / App Store’da" ("Coming soon" artık yanlıştı).
  Karar: "Out on iOS / iOS’ta çıktı" denendi, TR büyük harfte "İOS" oluyordu → "App Store’da". Karta App Store bağlantısı
  da eklenmişti, ~1000–1050 px'te alt satırı kaydırıp kart sırasını uzattığı için kaldırıldı (bağlantı haberde).
- **`assets/site.css`** "Home: news" bloğu: `.news`, `.news-list`, `.news-item` (`.contact-resource` gibi kart), `.news-meta`
  (`.game-tags` gibi); hap stili `.game-tags span:last-child,.news-meta span` ortak kuralında; metin rengi `--ink-soft`;
  mobil tek sütun + `22px 20px`; forced-colors ve print listelerine `.news-item`. `site.css?v=5` → `v=6` bütün 15 HTML'de.
- `README.md` bölüm listesi: `01 Our games · 02 News · 03 The studio · 04 Contact`.
- **Yeni haber eklemek**: `.news-list`'in en üstüne yeni `<article class="news-item">` kopyala, `data-i18n` anahtarları
  `newsNTitle/Text/Date/Link` ve TR karşılıklarını `translations.tr`'ye ekle; etiket için `newsRelease`/`newsStudio`.
  İki sütun düzeni çift sayıda haberde dengeli; tek kalırsa son kart solda yalnız durur (kabul edilebilir).

### Doğrulama
- Yerel (`python3 -m http.server 8780`), yerleşik tarayıcı: 1280/1024/375 px, EN/TR; yatay kaydırma yok; 8 oyun kartı
  alt satırı 1024 px TR'de hepsi 57 px; TR büyük harfler doğru ("02 / HABERLER", "ÇIKIŞ", "APP STORE’DA").
- Bağımsız kontrol ajanı (ui-consistency:verifying): engelleyici hata yok; 4 tutarlılık bulgusu (kart bağlantısı satır
  kaydırması, kopya hap kuralı, `--text`/`--ink-soft` karışıklığı, yeni `border-top` + işe yaramayan `scroll-margin-top`)
  → hepsi düzeltildi, ölçülerek doğrulandı.
- graphify bu oturumda kuruldu (`graphify-init-project`); ürettiği `.claude/`, `.codex/`, `AGENTS.md`, `CLAUDE.md`,
  `.gitignore`, `.gitattributes` **bilerek commit edilmedi**: `deploy.yml` repodaki her dosyayı FTP ile siteye yüklüyor,
  araç dosyaları celikbasstudio.com'da herkese açık olurdu. Yerelde duruyorlar.

### Açık
- Homedawn iOS'ta yayına çıkınca: Homedawn kartı durumunu güncelle + Haberler'e çıkış haberi ekle (App Store id 6837619790).
- Grumpy Lift Android herkese açık olunca: haberdeki "Android sürümü yolda" cümlesini güncelle ya da yeni haber ekle.
- Repo'da `deploy.yml` her dosyayı yüklüyor (README, PROGRESS dahil). İstenirse FTP adımına hariç tutma listesi eklenebilir.

## 2026-11-21 — Grumpy Lift gizlilik ve destek sayfaları (yerel dal, henüz canlı değil)

Kullanıcı (Grumpy Lift oturumu): gizlilik politikası adresi için "celikbasstudio.com", destek e-postası
`ilker_celikbas@hotmail.com`. Mağaza formları (App Store / Google Play) gizlilik adresini zorunlu istiyor.

### Yapılanlar
- **`grumpy-lift/privacy.html`, `grumpy-lift/support.html`** (yeni): Coffee Stand sayfalarının iskeleti (başlık, sayfa
  menüsü, EN/TR bölümleri, dil betiği, `site.css?v=5`), içerik Grumpy Lift deposundaki `web sitesi/privacy.html` ve
  `support.html`'den (D36 sonrası "veri toplanmıyor" metni; yürürlük 21 Kasım 2026). Destek SSS'leri `<details>` yerine
  sitenin `h3 + p` düzeninde. `theme-color` `#141b19` (kart rengi).
- **`index.html`**: Grumpy Lift kartına Destek / Gizlilik bağlantıları (Coffee Stand kartıyla aynı `game-actions`
  düzeni, `data-localized-href`); "Coming soon" etiketi duruyor.
- `README.md` dosya listesine iki sayfa.

### Doğrulama
- Yerel sunucu (`python3 -m http.server 8781`), yerleşik tarayıcı: iki sayfa EN/TR doğru başlık ve içerik, konsol
  hatası yok; 375 px'te yatay kaydırma yok; ana sayfa kart bağlantıları TR'de `#tr`'ye gidiyor.

### Açık
- Dal `feature/grumpy-lift-pages` yalnız yerelde. Canlıya almak için: push → PR → merge (`deploy.yml` FTP), sahip onayıyla.
- Canlıdan sonra Play Console ve App Store Connect'e `https://celikbasstudio.com/grumpy-lift/privacy.html` girilecek.

## 2026-11-20 — Yeni oyun kartları (Grumpy Lift, Homedawn, Tiltumi); CANLIDA

Kullanıcı: "siteyi güncellemeden yeni oyunları ekle, codex'teki oyunu da gizli oyun olarak tut." Seçilen oyunlar (kullanıcı
seçti): Grumpy Lift, Homedawn, Tiltumi. Codex'te geliştirilen oyun adı verilmeden mevcut **"Mystery game"** kartında kalıyor.
**Repo herkese açık:** o oyunun adını hiçbir dosyaya, commit mesajına ya da PR'a yazma.

### Yapılanlar
- **Repo yerelde**: `ilkerc1/celikbasstudio` → `/Volumes/KIOXIA/Uygulamalar/celikbasstudio` (kullanıcının seçtiği konum).
  Daha önce bu Mac'te hiç klonu yoktu.
- **Yayın akışı**: önce yalnız yerel dal (kullanıcı "siteyi güncellemeden" dedi) → kullanıcı "pushla" → dal push + PR
  #9 → kullanıcı "Merge et, canlıya al" → merge commit `1cb7d2a`
  (`main`). `deploy.yml` FTP koşusu 44666838272 başarılı.
- **`index.html`**: 3 yeni kart (`#grumpy-lift`, `#homedawn`, `#tiltumi`), Daily Orders'tan sonra ve Mystery'den önce.
  Mevcut kartlarla aynı yapı: `data-i18n` metinler + TR karşılıkları betikteki `translations.tr` içinde, `data-i18n-alt`,
  durum etiketi "Coming soon" (`dailyStatus` anahtarı yeniden kullanıldı), alt satırda tür + `iOS / Android`.
  Oyun sayfası/gizlilik/destek bağlantısı YOK (henüz bu sitede sayfaları yok). Üstteki oyun dizinine 3 bağlantı eklendi
  (4 sütunlu ızgarada 4+3 diziliyor). Kart numaraları `/ 04` → `/ 07`; "Four/Dört" → "Seven/Yedi" (dizin alt başlığı +
  bölüm başlığı); EN meta açıklaması ve TR açıklama yeni oyunları sayıyor.
- **Mystery kartı** `game-mystery-paired` sınıfıyla tam satır yerine Tiltumi'nin yanında ikinci sütunda (7 kart tek sayı,
  yoksa Tiltumi'nin yanı boş kalıyordu). Mobilde zaten tek sütun.
- **`assets/site.css`**: `.game-grumpy/.game-homedawn/.game-tiltumi` `--visual` renkleri (`#141b19`, `#0b4450`,
  `#f58c38`); `.game-visual-icon` = kare uygulama ikonunu kart görselinde ortalı, yuvarlak köşeli gösterir (diğer kartlarda
  logo ortada nefes alıyor, ikonlar tam boy kaplıyordu); `.game-mystery.game-mystery-paired …` kuralları (iki sınıflı
  seçici şart, yoksa eski `.game-mystery …` kuralları sonra geldiği için kazanıyor — bağımsız kontrol yakaladı).
  `site.css?v=4` → `v=5` bütün 11 HTML'de (README kuralı).
- **Görseller** `assets/img/`: `grumpy-lift-icon.png` (Grumpy Lift `unity/Assets/Branding/icon-1024.png`),
  `homedawn-icon.webp` (Homedawn `Assets/Homedawn/Branding/app_icon.png`), `tiltumi-icon.webp`
  (Tiltumi `UnityProject/Assets/CargoBalance/Content/Brand/AppIcon.png`); 512 px, `sips` + `cwebp -q 86`.
- Metinler oyunların kendi kaynaklarından: Grumpy Lift `web sitesi/index.html` + `docs/store/listing.md`, Homedawn
  `AGENTS.md`, Tiltumi `README.md`.
- `README.md` oyun listesi güncellendi.

### Doğrulama
- **Canlı** (https://celikbasstudio.com): üç kart, `game-mystery-paired`, "Seven worlds", `site.css?v=5` HTML'de; üç ikon
  200 döndü; `site.css?v=5` yeni kuralları içeriyor; tarayıcıda 7 kart görseli yüklendi, konsol hatası yok.
- Yerel sunucu (`python3 -m http.server 8780`), yerleşik tarayıcı: 1280 px ve 375 px; yatay kaydırma yok (scrollWidth 375);
  EN↔TR geçişi yeni metinleri, alt'ları, başlığı ve meta'yı doğru çeviriyor; konsol hatası yok; Mystery ile Tiltumi görsel
  yükseklikleri eşit (310,8 px), gövde boşlukları eşit.
- Bağımsız kontrol ajanı (ui-consistency:verifying): tek kusur buldu (yukarıdaki seçici özgüllüğü), düzeltildi ve
  ölçülerek doğrulandı. Gizli oyunun adı diff'te yok. "Low contrast" tasarım uyarıları yeni kartlar için yanlış alarm
  (o renkler yalnız lacivert Mystery kartında). Bakılmayanlar: 820–1000 px arası genişlik.

### Açık
- **Tiltumi adı geçici** (Tiltumi README: "pending name clearance"). Ad değişirse kart + dizin + meta + TR metinleri güncellenmeli.
- Grumpy Lift için bu sitede gizlilik/destek sayfaları henüz yok. Hazır taslaklar Grumpy Lift `web sitesi/` klasöründe, ama
  yer tutucular dolu değil ve gizlilik metni Unity IAP veri kararına bağlı (Grumpy Lift PROGRESS v0.27). Mağazaya
  göndermeden önce bu sitede `grumpy-lift/privacy.html` + `support.html` gerekli.
- "New games are on the way" kartının metni ("adları burada görünecek") hâlâ Mystery ve diğer oyunlar için doğru; isterse
  kullanıcı değiştirebilir.
