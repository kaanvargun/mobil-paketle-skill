---
name: mobil-paketle
description: Bir web uygulamasını Android (telefon/tablet) ve iOS (iPhone/iPad) uygulamasına çevirirken ZORUNLU kontrol listesi (Capacitor). "APK yap", "Android'e çevir", "iOS/iPad uygulaması", "telefona uygulama", "Capacitor", "mağazaya koy" denince ya da mevcut bir Capacitor projesinde ekran/bildirim/izin sorunu çıkınca ÖNCE oku. Kullanıcının görmeden önce yakalanması gereken tipik sorunları (durum çubuğu çakışması, kaydırma çubuğu, geri tuşu, bildirim, indirme, klavye, iPad düzeni...) baştan çözer.
---

# Web → Android / iOS (Capacitor) kalıcı kurallar

Hedef: kullanıcı telefonu açtığında **hiçbir** "web sayfası gibi" iz görmesin. Aşağıdaki her madde ilk sürümde yapılır, sonradan şikâyetle değil. Kod kalıpları (çubuk rengi eklentisi, geri tuşu, share/saveFile köprüsü, klavye, öneri kartı, FCM, gömülü sayfa ağ katmanı) `references/ornek-kod.md`'de: proje dosyasına bakmadan oradan al.

Görsel/düzen kararları (tablet düzeni, uygulama hissi, gözden kaçanlar) `tasarim` skill'inde: arayüze dokunmadan önce onu da yükle.

## 0. Karar ve ortam
- Yöntem: **Capacitor** (aynı React/Vite kodu + yerel eklentiler). TWA/PWA iOS'ta bildirim ve arama için zayıf. Tam yerel uygulama ancak kullanıcı isterse.
- Sunucu varsa `server.url` = canlı adres (aynı köken: çerez, CSP, WS değişmez; web güncellemesi mağazasız gelir). Yalnız statik uygulamada `webDir` paketlenir.
  - `server.url` kullanılıyorsa çevrimdışı açılış beyaz/hata sayfası verir. `server.errorPath` ile paket içi "Bağlantı yok, tekrar dene" sayfası ekle.
  - Sayfa pakette gömülüyse (`webDir`, `server.url` yok) köken `https://localhost`: çerez yok, Bearer + CORS kökenleri gerekir (`references/ornek-kod.md` §7).
- Android araçları bu bilgisayarda:
  - SDK: `%LOCALAPPDATA%\Android\Sdk`.
  - JDK 21: `C:\Program Files\Eclipse Adoptium\jdk-21.*` (`JAVA_HOME` ver; varsayılan 17 Capacitor 9'a yetmez).
  - `android/local.properties` içinde `sdk.dir`.
- Test: önce USB'deki gerçek telefon (`adb devices`; güncel Android sürümü). Tablet için ayrıca emülatör ya da gerçek tablet.
  - Her değişiklikten sonra kur → aç → `adb exec-out screencap -p` → görüntüye bak.
  - Bitince `gradlew --stop`.
- iOS: Mac + Xcode gerekir. Mac yoksa Codemagic / GitHub Actions macOS ile derlenir. Apple Developer (99 $/yıl) kullanıcı hesabıyla açılır, Claude açmaz.

### Cihazda test teknikleri (kullanıcıyı yormadan)
- Telefonda test/kurulumdan ÖNCE kullanıcı telefonu kullanıyor mu bak: `adb shell dumpsys activity activities | grep topResumedActivity` + `dumpsys window | grep isKeyguardShowing`. Başka uygulama öndeyse ekranı kapatma/uygulama açma yok; kurulum yalnız arka planda ve uygulama açmadan; aramadaysa hiç dokunma.
- Birden çok cihaz/emülatör bağlıysa her `adb` komutuna `-s <seri>`. Telefonun ön planında başka uygulama varsa (kullanıcı ya da başka oturum) araya girme, sor.
- Ekran kilitliyse PIN girme: web kısmını Playwright cihaz öykünmesiyle (`devices['Pixel 7']`, `devices['iPhone 13']`) dene, telefonu kullanıcı açınca dön.
- WebView'a dokunmadan test: debug ya da release fark etmez, `adb forward tcp:9233 localabstract:webview_devtools_remote_<pid>` → `chromium.connectOverCDP('http://localhost:9233')` → `page.evaluate` ile link/indirme/paylaşma tetikle; ön plan uygulamasını `dumpsys activity activities | grep topResumedActivity` ile doğrula. Gerçek kişilere mesaj atarak test etme.
- Bildirim testi: sunucuda küçük betikle kendi FCM jetonuna gönder → `dumpsys notification --noredact` (small icon kaynak adı `aapt2 dump resources` ile).
- Çevrimdışı testi: `cmd connectivity airplane-mode enable/disable` (kullanıcı telefonu boş dediyse), sonra mutlaka kapat.
- Test dosyalarını MediaStore'dan sil: `content delete --uri content://media/external/images/media --where "_display_name='x'"` (Git Bash'te `MSYS_NO_PATHCONV=1`).

### iPhone web (Safari) tuzakları: WebKit ile test ZORUNLU
- Chromium testi iPhone'u temsil etmez. `npx playwright install webkit` + `webkit.launch()` + `devices['iPhone 13']` ile ana akışı (giriş, listeden sohbete gir, mesaj gönder, sekmeler) `pageerror` dinleyerek gez.
- Ana ekrana eklenmemiş Safari'de `Notification` global'i YOK; `ServiceWorkerRegistration.getNotifications` yok. Her erişim `typeof ... === 'function'/'undefined'` korumalı. Tek korumasız çağrı React ağacını çökertir → "dokununca sayfa gidiyor".
- Modül düzeyinde `class X extends AudioWorkletNode` yapan kütüphaneler (gürültü engelleme vb.) statik içe aktarılırsa API'si olmayan tarayıcıda uygulama AÇILIŞTA çöker: yalnız kullanılacağı an `await import()` + API kontrolü.
- Mobilde Enter = yeni satır, gönderme düğmeyle (testte düğmeye tıkla).
- iPhone Safari: tarih seçici `showPicker()` ile gizli input'tan açılmayabilir; input'u düğmenin üstüne şeffaf koy. Video otomatik oynatma sessize düşer. Gizli sekmede IndexedDB yok: kalıcı depoya erişimi `try/catch` ile koru.
- iPad/iPhone'da başka parmak ekrandayken `click` GELMEZ: çok parmaklı ekranlarda (enstrüman, oyun) düğmeler `touchstart`/`pointerdown` ile; touchcancel'da basılı durumu sıfırla. Ses (`AudioContext`) ilk dokunuşta açılır, kapalıysa "Ses kapalı" ipucu göster. Ayrıntı: `references/oyun-port-genel.md`.

- iPhone Safari arka plana alınınca mikrofonu DURDURUR (track ended/muted), web'den engellenemez. Yap: arama sürerken `navigator.audioSession.type='play-and-record'` (iOS 16.4+), `visibilitychange` → görünür olunca ölü mikrofonu yeniden al + `replaceTrack`, duraklamış `audio/video` öğelerine `play()`. Kesintisiz arka plan araması = yerel iOS uygulaması (kullanıcıya açıkça söyle).

## 1. Ekran (ilk sürümde hepsi)
- **Durum çubuğu / çentik / alt hareket çubuğu:**
  - Android 15+ uygulamayı tüm ekrana yayar (`EdgeToEdge`). iOS'ta çentik ve ana ekran çizgisi var.
  - Sayfa `viewport-fit=cover` ise içerik çubukların ALTINA girer. İki doğru yol var:
    - (a) **Önerilen:** uygulamada `viewport-fit=cover` kaldırılır. Capacitor SystemBars WebView'a yerel boşluk verir; bütün pencere, dialog ve top-layer öğeler kendiliğinden düzelir.
      - Yöntem: `appendUserAgent: '<Ad>App'` ekle. `index.html` başındaki satır içi betik bu UA'yı görünce viewport meta'sını değiştirir ve `html[data-native]` koyar.
      - Satır içi betik CSP hash'liyse hash'i yenile.
    - (b) cover kalır, HER sabit/tam ekran öğe `env(safe-area-inset-*)` ile içeri alınır. Dialog ve top-layer kolay kaçar; tercih etme.
  - Çubukların arkası tema renginde olmalı. Android'de küçük yerel eklenti yaz: `decorView.setBackgroundColor` + `WindowInsetsControllerCompat.setAppearanceLight*Bars`. `meta[name=theme-color]` ve tema değişimini izle (kod: `references/ornek-kod.md` §1). iOS'ta `StatusBar.setStyle` + arka plan rengi.
- **Web izleri:**
  - Sağdaki kaydırma çubuğu: `webView.setVerticalScrollBarEnabled(false)` + CSS `html[data-native] ::-webkit-scrollbar{display:none}`.
  - Esneme / aşağı çekince sayfa iner: `setOverScrollMode(OVER_SCROLL_NEVER)` + `overscroll-behavior:none`. iOS'ta `ios.scrollEnabled` / `contentInset` ayarla.
  - Dokununca mavi vurgu: `-webkit-tap-highlight-color: transparent`.
  - Uzun basınca metin seçme / bağlam menüsü: arayüz öğelerinde `user-select:none; -webkit-touch-callout:none`. Mesaj metni seçilebilir kalır.
  - Çift dokunma / tutam yakınlaştırma: viewport `maximum-scale=1` yalnız uygulamada. Erişilebilirlik için yazı boyutu ayarı uygulama içinde olsun.
  - `100vh` yerine `dvh`. Klavye açılınca yazma alanı görünür kalmalı: Android `adjustResize`, iOS `Keyboard` eklentisi `resize: 'native'`. Klavyeyle mutlaka dene.
  - Açılış ekranı (splash) tema renginde, beyaz flaş yok. WebView arka planı da tema rengi.
- **İkonlar:**
  - `@capacitor/assets`; adaptive ikonda arka plan **renk** olmalı (mipmap yoksa derleme kırılır).
  - Android bildirim simgesi tek renk (`ic_stat_*`, beyaz + şeffaf). Yoksa durum çubuğunda beyaz kare çıkar.
  - iOS 1024 px ikon (şeffaflık yok).
- **Alt menü:** profil/ayarlar girişi üst köşede değil alt sekme çubuğunda (başparmakla ulaşılır; profil fotoğrafı simge olur).
- **Tablet / iPad:**
  - Telefon düzeni ortada dar sütun gibi kalmamalı: geniş ekranda liste + sohbet yan yana (iki bölme).
  - Yatay ve dikey döndürme, iPad Split View / Slide Over (dar genişlik), harici klavye kısayolları.
  - Her ekranda 360 / 768 / 1024 / 1366 genişlikte görüntü al.
  - iPhone/iPad ölçüleri (dp): iPhone SE 375×667, 15 393×852, Pro Max 430×932; iPad mini 744×1133, Air 820×1180 (+yatay), Pro 13" 1032×1376 (+yatay); Split View / Slide Over 320, 375, 507, 678. Android emülatörde `wm density 320` + `wm size <dp×2>` ile hepsini bir betikte gez (bitince `wm size reset`, `wm density reset`).
  - Kırılma noktaları tek yerde (Compact <600, Medium 600–840, Expanded ≥840) ve pencere yüksekliği şartı (≥480dp): yatay telefon tablet sayılmaz. Yön kilidi yalnız kısa kenar <600dp'de; Android 16 (targetSdk 36) sw≥600'de yön kilidini zaten yok sayar.
  - Video oynatıcı: dikey ekranda (telefon, iPad) altyazı ekranın dibinde değil videonun hemen altında; büyük ekranda altyazı yazısı video yüksekliğiyle büyür (telefonda değişmez); tablette yan panel (sözlük/ayar) açıkken altyazı panelin solunda kalır.

## 2. Davranış
- **Android geri tuşu:** açık pencere → kapat. Yerel `<dialog>` sahte Esc keydown ile KAPANMAZ: en üstteki `dialog[open]` için `.close()` çağır, diğerlerine Esc gönder. Alt sayfa → geri. Ana ekranda **uygulamayı kapatma, arka plana al** (`App.minimizeApp()`).
- **Dış linkler** sistem tarayıcısında açılır (`@capacitor/browser` ya da `allowNavigation` dışını yakala). Uygulama WebView'ında başka site açılmaz.
- **İndirme** (yedek zip, medya "İndir") WebView'da ÇALIŞMAZ. Yakalama evresinde `a[download]` tıklamasını tut → fetch → `@capacitor/filesystem` (Cache) → yerel eklentiyle MediaStore'a kaydet (izinsiz, Android 10+: resim/video Galeri, diğer Download/<App>) + toast; eski sürümde `@capacitor/share`. Paylaş sayfasında "cihaza kaydet" seçeneği YOK, tek başına yetmez. Programla yapılan `a.click()` de yakalanır.
- **Dosya seçme ve kamera:** `<input type=file>` çalışır. `capture` ile kamera açılır. Sohbet/paylaşım olan uygulamada ek menüsüne ayrı "Kamera" girişi koy (`capture="environment"`, foto+video). İstemci küçültme sınırı düşük kalmasın (4K = 3840 px uzun kenar, kalite ≥0.9); profil fotoğrafı için tam ekran kırpma (sürükle, odaklı iki parmak, çift dokun, döndür).
- **Mikrofon, kamera, konum, bildirim izinleri:**
  - Android manifest'e `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `ACCESS_*_LOCATION`, `POST_NOTIFICATIONS`.
  - iOS `Info.plist`'e `NS*UsageDescription` (Türkçe, açıklayıcı; yoksa uygulama çöker ya da reddedilir).
  - `getUserMedia`'yı gerçek cihazda ara.
- **Paylaşım** (`navigator.share`) → `@capacitor/share`.
- **Pano, titreşim:** `@capacitor/clipboard`, `@capacitor/haptics`.
- **Derin bağlantı:** davet linkleri uygulamada açılsın.
  - Android App Links: sunucuda `/.well-known/assetlinks.json` (imza SHA-256 ile).
  - iOS Universal Links: `apple-app-site-association`.
- **Arka plan / ön plan:** `App` `appStateChange` → WS yeniden bağlan, okunmamışları tazele.

## 2b. Web'den uygulamaya geçiş (davetle gelen kişi)
- **ZORUNLU, her uygulamada ilk sürümde:** uygulamayı tarayıcıdan kullanan herkese platformuna göre öneri kartı. Tek bileşen, platforma göre içerik:
  - Android tarayıcı → "Android uygulaması": APK indir + "Uygulamada aç" (aşağıda).
  - iPhone/iPad Safari → IPA varsa "iPhone uygulaması" (`<host>/ios` kurulum sayfası; yalnız kayıtlı cihaza kurulur, değilse iletişim) + her durumda Paylaş › **Ana Ekrana Ekle** yönergesi (web bildirimi yalnız ana ekrandan çalışır). Safari'de `beforeinstallprompt` yok.
  - Masaüstü Chrome/Edge → `beforeinstallprompt` yakala, "Uygulama olarak yükle" düğmesi (`prompt()`).
  - Gösterme: uygulama içinde (`data-native`/Capacitor), standalone (ana ekrandan açılmış), aramada, sohbet içinde (yazma alanını örter). Kapatılınca 14 gün sorma (localStorage). Birincil düğmeyi örtmesin (ekran görüntüsüyle bak). Bildirim kartıyla çakışırsa tek kart göster.
  - Kod: `references/ornek-kod.md` §5 (algılama, intent, gizleme koşulları). iOS ana ekran kartı aynı mantık (`standalone` değilse göster).
- Herkese açık APK = release imza; debug APK yayınlanmaz.
- Web kodu uygulamanın içindeyse (`webDir` paketli, `server.url` yok) web değişikliği uygulamaya yeni APK + IPA ile gider; iOS'ta Mac'siz yol zsign (referans).
- Web'de telefon tarayıcısına öneri kartı: Android → imzalı APK indir (sunucudan `content-type: application/vnd.android.package-archive`, `content-disposition: attachment`) + "Uygulamada aç". iOS → Paylaş › Ana Ekrana Ekle (iOS'ta web bildirimi yalnız ana ekrandan çalışır). Uygulama içinde, standalone'da, masaüstünde gösterme; kapatılınca günlerce sorma. Kart birincil düğmeyi (Başla/Katıl) ÖRTMESİN: ekran görüntüsüyle bak.
- "Uygulamada aç" = `intent://host/yol#Intent;scheme=https;package=<appId>;S.browser_fallback_url=<apk>;end`. Giriş yapmış kişide hesap bağlama koduyla aç → uygulamada yeniden kayıt/giriş yok. Aynı alan içi link tıklaması App Link'i TETİKLEMEZ, intent gerekir.
- App Links: manifest `autoVerify` intent-filter (yalnız gereken yollar: davet, bağlama) + `/.well-known/assetlinks.json` (release imza SHA-256). JS: `App.addListener('appUrlOpen')` + `App.getLaunchUrl()` → pushState + popstate.
- İmza anahtarı proje DIŞINDA (`~/.android-keys/<app>-release.jks` + .properties, build.gradle oradan okur). Debug imzalı kurulumdan release'e geçiş = kaldır + yeniden giriş: bunu kullanıcıya baştan söyle, ilk dağıtımı release ile yap.

## 3. Bildirim (web push WebView'da YOK)
- Android: FCM. Firebase projesi kullanıcının Google hesabında açılır.
  - Koşul kabulü ve anahtar oluşturma için kullanıcı onayı al. Analytics ve Gemini kapalı.
  - `google-services.json` → `android/app/`.
- iOS: APNs anahtarı (.p8, Apple hesabı) → Firebase'e yüklenir, FCM üzerinden gider.
- İstemci: `@capacitor/push-notifications`.
  - Kanallar (mesaj / arama, önem düzeyleri).
  - Jeton → sunucu.
  - Dokununca ilgili ekranı aç.
  - `Notification` global'i WebView'da YOK: her `Notification.*` erişimini native dalında koru.
- Sunucu: FCM HTTP v1 (hizmet hesabı JWT; bağımlılıksız kod: `references/ornek-kod.md` §6).
  - Ölü jeton (`UNREGISTERED`, "not a valid FCM registration token") → sil.
  - Hizmet hesabı anahtarı yalnız sunucuda (600), bilgisayarda kopyası kalmaz.
- Uçtan uca: uygulamayı arka plana al → sunucudan gönder → `adb shell dumpsys notification` ile doğrula.
- SÜREN arama (gelen aramayla AYNI İŞTE yap, unutulmaz): arama başlayınca ön plan servisi (foregroundServiceType="phoneCall|microphone", izinler FOREGROUND_SERVICE_PHONE_CALL/_MICROPHONE + MANAGE_OWN_CALLS) + NotificationCompat.CallStyle.forOngoingCall(kişi, kapatIntent), setUsesChronometer. Yoksa: alta alınınca bildirim/durum çubuğu işareti yok VE Android arka planda mikrofonu keser. Servis JS arama durumundan başlar/durur; "Kapat" → plugin olayı → JS hangUp. Bluetooth kulaklık: BLUETOOTH_CONNECT izni + setCommunicationDevice (WebView izinsiz BT'yi görmez, sesi hoparlöre verir).
- Kilit ekranı (gelen arama): Android 14+ elle kurulan uygulamada USE_FULL_SCREEN_INTENT KAPALI gelir → `nm.canUseFullScreenIntent()` kontrol et, kapalıysa uygulamada kart + `Settings.ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT`. Kilit üstünde açılınca arama ekranı gelene kadar içerik GÖRÜNMESİN (WebView alpha 0 → örtü → göster); arama yoksa birkaç sn sonra kilidi geri ver (`setShowWhenLocked(false)`). Bildirimde Reddet (BroadcastReceiver + yerel depodaki oturum anahtarıyla API) ve Cevapla (uygulamayı açıp o aramayı otomatik kabul).
- Gelen arama:
  - Android: arama push'u YALNIZ VERİ (bildirim bloğu yok, ttl ≈ çalma süresi) → Capacitor'ın `MessagingService`'ini manifest'te `tools:node="remove"` ile kaldır, onu genişleten kendi servisin (`super.onMessageReceived` çağır) zil sesli kanal + `FLAG_INSISTENT` + `setFullScreenIntent` + `setTimeoutAfter` ile bildirimi kurar. `USE_FULL_SCREEN_INTENT` izni. Uygulama `onResume`'da zili sustur; sunucu yeniden bağlanana çalan aramayı tekrar iletmeli. Kilit ekranı üstü (`setShowWhenLocked`) yalnız arama sürerken: arama bitince/küçültülünce ve arama hiç gelmediyse birkaç sn sonra kaldır (yoksa kilitsiz sohbet açığı). App modülüne `firebase-messaging` bağımlılığını ekle (eklentininki `implementation`). Tam çözüm: `ConnectionService`/CallStyle + yerelden reddetme (oturum anahtarı yerelde olmalı).
  - iOS: PushKit + CallKit. iOS'ta VoIP push CallKit göstermezse uygulama kapatılır.

## 4. Yayın
- **Android imza anahtarı** (keystore) bir kez üretilir. Yeri ve şifresi kullanıcıda saklanır; git'e ve yedeğe dikkat. Kaybolursa güncelleme yayınlanamaz; bunu kullanıcıya söyle. Anahtarı sunucuya/uzak servise kendin kopyalama (izin reddeder, gerek de yok): yedeği kullanıcıya aldır. Mevcut anahtarı üzerine yazma, yeniden üretme.
- **Yayın otomasyonu:** sürüm artır → derle → yükle → canlıda doğrula tek betikte (`apk-yayinla.ps1`, `surum-yayinla.ps1` kalıbı) ve bunu sen çalıştır; kullanıcıya 5-6 adımlı elle iş ya da "şunları dene" test listesi verme. Yarım/denenmemiş sürümü yayınlama; gerçek cihaz gerektiren kalan tek adımı tek cümleyle iste.
- Her sürümde `versionCode` artar. `targetSdk` güncel tutulur (Play şartı).
- Dağıtım: Play Console (25 $ bir kez, kullanıcı hesabı; gizlilik politikası adresi + veri güvenliği formu) ya da doğrudan APK.
- iOS App Store:
  - Sırf web sarmalayıcı reddedilir (Guideline 4.2). Yerel push, paylaşım, kamera gibi gerçek yerel özellikler olmalı.
  - Hesap silme uygulama içinden yapılabilmeli (5.1.1).
  - Giriş için test hesabı ver.

## 4b. Capacitor sahadan dersler (kod: `references/ornek-kod.md` §1, §3, §4)
- Koyu uygulamada çubuk simgeleri telefon/iPad AÇIK temadayken siyah kalır: Android `EdgeToEdge.enable(this, SystemBarStyle.dark(TRANSPARENT), SystemBarStyle.dark(TRANSPARENT))`, iOS Info.plist `UIUserInterfaceStyle=Dark`.
- `<a download>` iki platformda da sessizce çalışmaz. Tek `saveFile(file)`: iOS → `navigator.share({files})` (Dosyalar'a Kaydet); Android → Filesystem `Directory.Documents` + `<Uygulama>/<ad>-<zaman>.<uzantı>` (eski kurulumun dosyasının üstüne yazılamaz, ada zaman ekle) + toast.
- Android WebView'da `navigator.share` YOK: `@capacitor/share` ile `navigator.share/canShare` köprüsü kur (dosyaları `Directory.Cache`'e yaz, uri ver; iptalde AbortError fırlat) → eski kod değişmeden çalışır.
- Klavye: iOS sayfayı küçültmez (visualViewport farkı → `--kb`), Android küçültür (innerHeight o yönün en büyüğünden 150 px+ düşer). İkisinde de `body.kb` → alt menü/mini çalar gizli.
- Tablet: ≥1024 px'te alt çubuk yerine soldan dikey menü; `--tabbar:0` yapınca alttaki sabit öğeler kendiliğinden iner, sol kenarları `--rail` kadar kaydır.
- Gerçek cihazda hızlı test: debug APK'da WebView incelenebilir → `adb shell pidof <paket>` → `adb forward tcp:9333 localabstract:webview_devtools_remote_<pid>` → Playwright `connectOverCDP` ile `Capacitor.Plugins.*` çağır, CSS/durum ölç; klavye için `adb shell input tap x y` (konum = rect × devicePixelRatio). Bitince `adb forward --remove`.
- Gradle `SDK location not found`: `ANDROID_HOME=%LOCALAPPDATA%\Android\Sdk` ver.
- iOS imza ve dağıtım (Mac'siz): ortak dağıtım sertifikası, Ad Hoc kurulum, `zsign` ile yeniden imza, Codemagic/GitHub Actions macOS derleme.
- Ana ekran (PWA) uygulaması / WebView güncellenmiyor, eski sürüm geliyor (SW no-store, `?v=`, visibilitychange): `references/pwa-guncelleme.md`.
- Masaüstü oyununu web+mobil taşıma (dokunmatik joystick, sanal FS kalıcılık, başlatma kapısı): `references/oyun-port-genel.md`.

## 4c. iOS kabuğu (Capacitor)
- `npx cap add ios` şablonundaki SPLASH BEYAZ (2732 px) → tema renginde + sembolle yeniden üret; config `backgroundColor` tema rengi.
- iOS: `ios.contentInset: 'never'` + viewport'a YALNIZ iOS'ta `viewport-fit=cover` (UA'da iPhone/iPad/Macintosh) + başlık kapsayıcısına `pt-[env(safe-area-inset-top)]`, alt menü/yazma alanına `pb-[env(safe-area-inset-bottom)]`. `'always'` KULLANMA: içerik çentik/ana çizginin içine sıkışır, üstte ve altta düz renk şerit kalır (iPad'de "web sayfası gibi" görünür). `scrollEnabled: false` sayfa esnemesini keser.
- Durum çubuğu simge rengi: `@capacitor/status-bar` `setStyle` temayı izlesin (Android `Bars` eklentisi iOS'ta yok, platforma göre dallan). Klavye: `@capacitor/keyboard` `resize: 'native'`.
- Android'e özel yerel eklentiler (Saver, CallLock...) iOS'ta reddeder: her çağrı `.catch()`'li olsun; indirme yedeği `Share.share({files})` iOS'ta "Görüntüyü Kaydet / Dosyalar'a Kaydet" verir (NSPhotoLibraryAddUsageDescription şart).
- Ortak profil = push/Universal Links/CallKit yeteneği YOK: iOS'ta yerel push kapalı (FCM dalı yalnız `getPlatform()==='android'`), "ana ekrana ekle" kartı iOS uygulamada gizli.
- Derleme Codemagic API ile tek betik (`codemagic.ps1`): özel depo + salt okunur deploy key → `POST https://api.codemagic.io/apps/new` {repositoryUrl, sshKey{data: base64, passphrase:null}} → değişkenler (`/apps/<id>/variables`, grup "imza") → `POST https://codemagic.io/api/v3/apps/<id>/builds` {workflow_id, branch} (yanıt `data.id`) → `GET /api/v3/builds/<id>` `data.status` (finished/failed/canceled/timeout) → artefakt `api.codemagic.io/artifacts/.../X.ipa` x-auth-token ile iner. Token DPAPI ile şifreli saklanır (sonraki derlemeler sorulmadan). Belgeler: `docs.codemagic.io/<yol>.md` ya da `/llms-full.txt` (HTML sayfası boş gelir).
- Ad Hoc'ta arkadaşın UDID'si: kendi sunucunda `/udid` sayfası + "Profile Service" mobileconfig (DeviceAttributes UDID/PRODUCT/VERSION) → iOS CMS imzalı plist'i POST eder (gövdeden `<key>UDID</key><string>` regex) → 301 ile sonuç sayfası. Sunucu `ProtectSystem=strict` ise yalnız `data/` yazılabilir. Sonra ASC API `POST /v1/devices` + yeni derleme.

## 4d. Yerel Android uygulaması (Compose) → sonra iOS
- Capacitor değil, Kotlin + Jetpack Compose ise: iPad/iPhone için Compose Multiplatform'a taşınacak varsay. Genişlik kararı yalnız `BoxWithConstraints` (veya `currentWindowAdaptiveInfo`) ile; `LocalConfiguration`, Activity, WindowManager düzen kodunda YOK. Android'e özel olanlar (yön kilidi, ExoPlayer, WebView, TTS, Toast, pano, dosya seçici) ayrı dosyada; projede "Android → iOS karşılığı" tablosu tut (AVPlayer, WKWebView, AVSpeechSynthesizer, UIPasteboard, PHPicker, `supportedInterfaceOrientations`).
- iOS'ta geri tuşu yok: her alt ekranda görünür geri/kapat düğmesi olmalı (yalnız `BackHandler`'a güvenme). Toast iOS'ta yok: bildirim/geri al için ortak Compose çubuğu.
- Telefonda tam tur (her sekme, alt ekranlar, oynatıcı yatay+dikey, her sheet, kaydet→liste→sil→geri al akışı, tarayıcı) + emülatörde iPhone/iPad matrisi; ikisi birlikte "bitti" sayılır.
- Test verisi: `adb exec-out run-as <paket> cat files/state.json` ile telefondaki veriyi al, emülatöre `push /data/local/tmp` + `run-as <paket> cp` ile koy (debug APK). Büyük medyayı `adb pull/push` ile taşı. Bitince emülatörde `pm clear`, kopyaları sil; telefonda eklediğin test kaydını uygulamadan sil.
- Emülatör tuzakları: `wm size` sonrası ekranda ikinci bir gezinme çizgisi görünebilir (emülatör izi, uygulama değil). Penceresiz (`-no-window`) emülatörde WebView siyah çıkabilir: telefonda doğrula. x86 emülatörde arm64 yerel kütüphaneler (ffmpeg, whisper) çalışmaz.
- Git Bash heredoc'una ters tırnaklı (`kod`) metin yazacaksan `<<'EOF'` (tırnaklı) kullan; yoksa ters tırnaklar komut olarak çalışır ve metin eksik yazılır.

## 5. Bitirme kontrolü (hepsi gerçek cihazda, ekran görüntüsüyle)
- [ ] Başlık durum çubuğunun altında, alt menü hareket çubuğunun üstünde; açık ve koyu temada çubuk renkleri doğru.
- [ ] Kaydırma çubuğu, esneme, mavi dokunma vurgusu, istemsiz yakınlaştırma yok.
- [ ] Klavye açılınca yazma alanı görünüyor.
- [ ] Arama: alta alınca süren arama bildirimi + durum çubuğu işareti, ses/mikrofon sürüyor; Bluetooth kulaklıkla ses kulaklıkta.
- [ ] Kilitli telefonda gelen arama: ekran açılıyor, kilit üstünde sohbet listesi görünmüyor, tam ekran izni kontrol ediliyor.
- [ ] iPhone web: WebKit (`devices['iPhone 13']`) ile ana akış `pageerror` sıfır; arka plandan dönüşte arama sesi geri geliyor.
- [ ] Geri tuşu: pencere → sayfa → arka plan.
- [ ] Bildirim geliyor (uygulama kapalı ve arka planda), dokununca doğru ekran açılıyor, simge tek renk.
- [ ] İzin istekleri anlaşılır; reddedilince uygulama çökmüyor, yol gösteriyor.
- [ ] İndirme, paylaşma ve dış link çalışıyor.
- [ ] İnternet yokken düzgün hata ekranı çıkıyor.
- [ ] Tablet / iPad: yatay + dikey, geniş düzen, Split View; iPhone/iPad ölçü matrisi (1. bölüm) emülatörde temiz.
- [ ] 360 ve 320 genişlik + yazı boyutu 1.3: bölünen kelime, kesilen düğme yazısı, bitişen sekme etiketi yok.
- [ ] Ses ve görüntülü arama (varsa) iki cihaz arasında; kulaklık / hoparlör.
- Kullanıcıya teslim etmeden önce bu listeyi kendin geç. Şikâyet gelmeden bul.
