# mobil-paketle — Claude Code mobil uygulama skill'i

Bir web uygulamasını Android (telefon/tablet) ve iOS (iPhone/iPad) uygulamasına çevirirken (Capacitor) ya da yerel Android (Jetpack Compose) uygulamasını her ekran boyutuna ve sonra iOS'a hazırlarken Claude Code'un ilk sürümde çözmesi gereken sorunların kontrol listesi.

## Ne yapar
- "Web sayfası gibi" izleri baştan kaldırır: durum çubuğu / çentik çakışması, kaydırma çubuğu, esneme, dokunma vurgusu, yakınlaştırma, klavye, beyaz açılış flaşı.
- Davranış: Android geri tuşu, dış linkler, WebView'da çalışmayan indirme ve paylaşma, dosya/kamera, izinler, derin bağlantı.
- Web'den uygulamaya geçiş kartı (Android APK, iPhone ana ekrana ekle, masaüstü yükle).
- Bildirim (FCM / APNs), süren ve gelen arama (ön plan servisi, CallStyle, kilit ekranı), Bluetooth ses.
- Yayın: imza anahtarı, Play, App Store kuralları; Mac'siz iOS derleme (Codemagic API) ve Ad Hoc dağıtım.
- Tablet / iPad: iki bölme, rail, Split View; iPhone ve iPad ölçü matrisi (emülatörde `wm size` ile), dar ekran + büyük yazı testi.
- Yerel Compose uygulaması: taşınabilir uyarlanır düzen, Android → iOS karşılıkları tablosu, oynatıcıda altyazı yerleşimi.
- Gerçek cihazda test teknikleri (adb, WebView'a CDP ile bağlanma, bildirim doğrulama, çevrimdışı testi) ve bitirme kontrol listesi.

## Kurulum
```bash
git clone https://github.com/kaanvargun/mobil-paketle-skill ~/.claude/skills/mobil-paketle
```
Windows (PowerShell):
```powershell
git clone https://github.com/kaanvargun/mobil-paketle-skill "$env:USERPROFILE\.claude\skills\mobil-paketle"
```

## Kullanım
Claude Code'da `/mobil-paketle` yaz ya da "APK yap", "Android'e çevir", "iPad uygulaması", "Capacitor" gibi bir istekte skill kendiliğinden yüklenir.

Kardeş skill'ler: [tasarim-skill](https://github.com/kaanvargun/tasarim-skill) (arayüz), [cihaz-test-skill](https://github.com/kaanvargun/cihaz-test-skill) (telefonda/emülatörde test), [yerel-uygulama-skill](https://github.com/kaanvargun/yerel-uygulama-skill) (Kotlin/Compose, SwiftUI). Üçünü birlikte kur: `mobil-paketle` test ve yerel uygulama işlerini onlara gönderir.

## Dosyalar
- `SKILL.md` — kurallar ve kontrol listesi (Türkçe).
- `references/ornek-kod.md` — hazır kod kalıpları: Android çubuk rengi eklentisi, geri tuşu, `navigator.share` köprüsü + dosya kaydetme, klavye, "uygulamayı yükle" kartı + intent bağlantısı, bağımlılıksız FCM HTTP v1.
- `references/pwa-guncelleme.md` — ana ekrana eklenen web uygulaması eski sürümde kalmasın (Service Worker, `?v=`, arka plandan dönüşte sürüm kontrolü).
- `references/ios-imza-dagitim.md` — Mac'siz iOS: ortak dağıtım sertifikası, TestFlight, Ad Hoc kurulum, `zsign` ile yeniden imza, Codemagic/GitHub Actions.
- `references/oyun-port-genel.md` — masaüstü oyununu web + telefona taşırken: dokunmatik joystick, çok parmaklı dokunma, kalıcılık, başlatma.
