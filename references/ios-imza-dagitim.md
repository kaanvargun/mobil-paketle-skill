# iOS imza, TestFlight, Ad Hoc, zsign, Codemagic (Mac'siz akış)

Kaynak: Flutter, Capacitor ve SwiftUI uygulamaları iOS çalışmaları, 2026-12. Gizli dosyalar (.p8, .p12, parolalar, anahtar/issuer kimlikleri, Team ID, UDID) burada YOK: kullanıcıda, GitHub/Codemagic secret'larında, yerelde `apple-imza/` (örnek projede) gibi gizli klasörde durur, depoya girmez.

## 1. Hızlı kontrol listesi (yeni uygulama)
- [ ] Bundle ID kayıtlı, App Store Connect'te uygulama açık (isim dünyada benzersiz; ana ekran adı `CFBundleDisplayName` ile ayrı).
- [ ] Admin yetkili API anahtarı -> secret'lar (`gh secret set AD < dosya`).
- [ ] Info.plist: `CFBundleDisplayName`, `ITSAppUsesNonExemptEncryption = false`.
- [ ] pbxproj: doğru `PRODUCT_BUNDLE_IDENTIFIER`, `DEVELOPMENT_TEAM`.
- [ ] Simge 1024 px, saydamlık yok.
- [ ] Workflow: `macos-26`, artan build numarası (`run_number`), geçici imza + `if: always()` temizlik.
- [ ] TestFlight: iç grup (kendin) ve/veya dış grup + herkese açık link.

## 2. Çalışan akış (GitHub Actions, TestFlight)
1. Apple (bir kez): developer.apple.com'da Bundle ID; App Store Connect > Apps > "+"; Users and Access > Integrations > App Store Connect API > **Admin** anahtar (.p8 bir kez iner).
2. GitHub secret'ları: .p8 base64, Key ID, issuer ID, takım ID.
3. CI (macos-26): derle (`flutter build ios --no-codesign --build-number <run_number>` ya da Capacitor: `npm ci --ignore-scripts` > `npx cap sync ios` > `xcodebuild -project ios/App/App.xcodeproj -scheme App archive`) > `xcodebuild archive` > Python betiği API ile sertifika + profil > sertifika geçici keychain'e, profil `~/Library/MobileDevice/Provisioning Profiles/<UUID>.mobileprovision` > `xcodebuild -exportArchive` (manuel imza; TestFlight method app-store, Ad Hoc `release-testing`/ad-hoc) > `xcrun altool --upload-app -t ios -f X.ipa --apiKey ... --apiIssuer ...` > `always()` adımı geçici profil/sertifikayı siler.
4. Test edici: TestFlight iç grup yalnız App Store Connect kullanıcılarını alır (davet kabulü gerekir). Herkes için dış grup + herkese açık link (ilk build Apple beta incelemesi, ~1 gün).

## 3. TEK ortak dağıtım sertifikası (YENİ UYGULAMADA BUNU KULLAN)
- Apple hesap başına en çok **3 dağıtım sertifikası**; uygulama sayısında sınır yok, bir sertifika sınırsız uygulamayı imzalar. Eskiden her CI kendi sertifikasını üretip sınırı doldurdu. Sonra ortak sertifika üretildi (bitiş 2027-12-09). Ad Hoc sertifikasını iptal edersen kurulu uygulama açılmaz (iOS OCSP ile saatler/günler sonra fark eder); panik yok, yeniden imzala.
- Dosyalar (gizli, depoya KOYMA): `apple-imza/ortak-dagitim.p12` (örnek projede) + `ortak-parola.txt` + `ortak.json`; üreten betik `ortak-sertifika.py` (p12 varsa durur, bir daha çalıştırma).
- **Yeni uygulama: sertifika ÜRETME**, yalnız profil aç (profil sayısında sınır yok):
  1. Secret'lar: `ios-ci/secret-yukle.ps1 -Depo <kullanici>/<depo>` (örnek projede) -> ASC_KEY_P8_BASE64, ASC_KEY_ID, ASC_ISSUER + ORTAK_P12_BASE64, ORTAK_P12_PAROLA, ORTAK_SERT_ID.
  2. CI: `ios-ci/.github/scripts/asc_imza.py kur <bundle> <cikis> <IOS_APP_ADHOC|IOS_APP_STORE> <OnekAdi>` (örnek projede) yalnız profil açar (bundle ID yoksa kaydeder); `sil` geçici profili ve "Created via API" geliştirme sertifikası kalıntılarını siler. Örnek iş akışları: `ios-ci/.github/workflows/muziklab-ios.yml` (örnek projede) (Capacitor), `mac-depo/.github/workflows/uzak-ios.yml` (örnek projede) (Flutter).
  3. Arşiv otomatik imzayla (API anahtarı), ihraç `signingCertificate = Apple Distribution` + uygulamanın profiliyle elle imza.
- Otomatik imzalı arşiv her temiz Mac'te "Apple Development: Created via API" sertifikası açar (10 tane birikmişti); `asc_imza.py sil` her derleme sonunda temizler.
- **Ad Hoc'ta 100 cihaz sınırı profildedir** (UDID listesi). ESign/Scarlet gibi "sınırsız" imzalayıcılar sızdırılmış Enterprise sertifikası kullanır: KULLANMA. Herkese dağıtım = TestFlight herkese açık link (10.000) / App Store / PWA.

## 4. Hatalar ve çözümleri
| Belirti | Sebep | Çözüm |
|---|---|---|
| `base64: error decoding base64 input stream` | PowerShell 5.1'de `$deger \| gh secret set` sona CRLF ekler | Mac'te base64'ü Python ile çöz, harf/rakam dışını at; ya da `gh secret set AD < dosya` |
| `401 NOT_AUTHORIZED` (JWT) | Key ID / issuer'da da CRLF | Değerleri temizle (harf, rakam, `-`) |
| `403 FORBIDDEN` (sertifika) | API anahtarı Admin değil | Admin anahtar oluştur |
| `Cloud signing permission error` (export) | Xcode bulut imzası API anahtarıyla olmaz | Kendi geçici sertifika + profilini üret, manuel imzayla export |
| `openssl pkcs12 -legacy` hatası | macOS openssl = LibreSSL | p12'yi Python `cryptography` ile üret: 3DES + SHA1 (`PBESv1SHA1And3KeyTripleDESCBC`), yoksa `security import` kabul etmez |
| `409 SDK version issue ... iOS 26 SDK` | Eski Xcode (macos-15 = Xcode 16) | `runs-on: macos-26`. Nisan 2027'den sonra Xcode 27 |
| `The job was not acquired by Runner` | GitHub Mac makinesi bulunamadı | Bölüm 5 |
| `DELETE /v1/profiles -> 500` | Apple geçici hata, sertifika kalıntısı | Silmede hata olursa devam et; her çalıştırma başında eski "CI" profil/sertifikalarını temizle |
| `could not find server in crate root` (iOS Rust) | Masaüstüne özel kod iOS'ta derleniyor | `#[cfg(not(target_os = "ios"))]` |
| `.sh: Permission denied` | Windows'tan gelen betiklerde izin yok | `git update-index --chmod=+x betik.sh` |
| TestFlight "davet kodu" istiyor, mail yok | İç davet mailleri gecikir; TestFlight başka Apple ID'de açık olabilir | Apple ID'yi kontrol et; kalıcı çözüm dış grup + herkese açık link |
| Capacitor 9 `cap sync`: "requires NodeJS >=24" | Node 22 | `setup-node` node-version: 24 |

Yapma: gizli dosyaları depoya koyma (açık depoda hiç); secret'ı PowerShell 5.1 borusuyla yükleme; her denemede elle sertifika üretme; macos-15 ile derleyip yükleme; build numarasını sabit bırakma (her yüklemede artmalı); commit'e anahtar kimliği/e-posta/parola yazma. "cancelled" mailleri = elle iptal ya da makine bulunamadı, kod hatası değil; asıl hata `gh run view <id> --log-failed`.

## 5. GitHub Mac makinesi alınamıyor (2026-12-09)
- Belirti: kuyrukta ~15 dk bekleyip `The job was not acquired by Runner of type hosted even after multiple attempts`. Neden: ücretsiz Mac makinelerinde yoğunluk, hesap/depo/kod sorunu DEĞİL (aynı saatte başka bir depo makine aldı; bir iş 2 kez düştü, 3. denemede aldı).
- Çözüm: `gh run rerun <id>`; arka planda döngü (bitene kadar bekle > başarılıysa çık > "not acquired" ise rerun > başka hata ise `gh run view --log-failed`), en çok ~8 deneme.
- Açık depo = Mac dakikası ücretsiz; özel depoda Mac dakikası 10 kat sayılır.
- Yeni depoda hiç makine gelmiyorsa iş akışını Mac alabilen depoya koy, kaynağı `actions/checkout` `repository:` ile diğer depodan çek (örnek proje). Secret'lar iş akışının çalıştığı depoda olmalı.
- Alternatifler: Codemagic (ücretsiz ayda 500 dk), MacinCloud, Scaleway Mac mini.

## 6. Herkese açık link (dış test)
- Dış test için doldur: test açıklaması + geri bildirim e-postası (her dil), gizlilik politikası URL'si, inceleme iletişimi (telefon `+90...`), yaş derecelendirmesi, içerik hakları, birincil kategori.
- Dış teste gönderme API ve sitede `422 Please try again later` verebilir; sözleşmeler aktifse hesap seviyesinde Apple sorunu: alan doldurmakla uğraşma, Apple Developer Support > TestFlight ile yaz; kendi cihazın için iç grup.
- İnceleme geçene kadar herkese açık link çalışmaz.

## 7. Kendi cihazına doğrudan kurulum (Ad Hoc), TestFlight'sız
- iOS'ta imzasız kurulum YOK. Ücretsiz Apple ID Sideloadly/AltStore: imza 7 günde biter. TrollStore yalnız eski iOS. En kısa yol Ad Hoc.
- Cihaz (UDID) uygulamaya değil GELİŞTİRİCİ HESABINA kaydedilir; bir kez kaydedilen cihaz hesabın tüm uygulamalarında geçerli.
- Her uygulamanın kendi Ad Hoc profili (IOS_APP_ADHOC); `asc_imza.py kur ... IOS_APP_ADHOC` hesaptaki tüm ENABLED cihazları profile ekler.
- İmza 1 yıl; yılda 100 cihaz (tür başına). Dağıtım sertifikası sınırı 3. Yeni Ad Hoc derlemesi eski aynı adlı imzayı silip yenisini koyar: eski sürüm açılmayabilir, yeni IPA'yı yeniden kur.
- Yeni cihaz: UDID al > hesaba kaydet (API `POST /v1/devices`) > yeni derleme ya da zsign ile yeniden imzala.
- Arkadaşın UDID'si: kendi sunucunda `/udid` sayfası + "Profile Service" mobileconfig (DeviceAttributes UDID/PRODUCT/VERSION) > iOS CMS imzalı plist'i POST eder (gövdeden `<key>UDID</key><string>` regex) > 301 ile sonuç sayfası. Sunucu `ProtectSystem=strict` ise yalnız `data/` yazılabilir.

## 8. Mac'siz güncelleme: zsign (web kabuklu uygulamalar)
- Mac yalnız kabuk için BİR KEZ. Sonra web dosyaları Windows'ta değişir, IPA yeniden imzalanır (dakikalar).
- Araç: `zsign.exe` (github.com/zhlynn/zsign Windows sürümü; SHA256SUMS ile doğrula; kopya `ios-ci/zsign/zsign.exe` (örnek projede)). Betikler: `ios-ci/guncelle.ps1` (örnek projede) (kabuk ipa'yı aç > `Payload/App.app/public` değiştir > zsign > yayınla), `profil-al.py` (Ad Hoc profili; yeni cihazda yeniler), `yayinla.ps1` (itms-services sayfası + manifest), `plist-esitle.py` (kaynak Info.plist'in basit anahtarlarını kabuk IPA'ya yazar).
- Komut: `zsign -k ortak-dagitim.p12 -p <parola> -m profil.mobileprovision -r <CFBundleVersion> -z 9 -o cikis.ipa Payload\App.app`
- Tuzaklar: (1) `-o` çıktısı Payload'ın üst klasörünün İÇİNDE olmasın ("Zip: Failed to open file"). (2) CFBundleVersion tek parça 32 biti aşmasın: `yyMMdd.HHmm`. (3) `-q` hatayı da gizler.
- Mac yine gerekir: eklenti, Info.plist izni (plist-esitle basit anahtarları halleder), simge, Swift kodu.
- Yeni Capacitor eklentisi (ör. `@capacitor/share`) Android'e hemen gelir, iOS kabuğunda yoktur: JS'te yalnız Android dalında çağır ya da iOS'ta web API'sini kullan; sonraki Mac derlemesinde kabuğa girer.

## 9. Capacitor iOS kontrol listesi
- Windows'ta `npm i -D @capacitor/ios@<core ile aynı>` + `npx cap add ios` çalışır (SPM). `ios/App/CapApp-SPM/symlinks` depoya KOYMA (Windows'ta bozuk; CI'daki `cap sync ios` kurar). `ios/.gitignore` public/ ve config'i dışlar; webDir'i depoya koy.
- Info.plist: `NSMicrophoneUsageDescription` (Türkçe), `UIBackgroundModes` audio (müzik), `ITSAppUsesNonExemptEncryption` false, `UIRequiredDeviceCapabilities` arm64 (şablondaki armv7 eski), `UIUserInterfaceStyle = Dark` (koyu uygulamada; yoksa iPad açık temada durum çubuğu yazısı siyah kalır). Simge `AppIcon-512@2x.png` 1024 px saydamsız.
- AppDelegate: müzik uygulamasıysa `AVAudioSession.setCategory(.playback)` (sessiz anahtar ve arka plan).
- Web: köken `capacitor://localhost` (sunucu CORS listesine ekle); `Capacitor.getPlatform() === "ios"`. iPhone'da webm/opus güvenilmez, MediaSource yok -> ses AAC/m4a. 16 px altı yazı kutusunda odakta büyütme -> viewport `maximum-scale=1`. Push: eklenti APNs anahtarı verir (FCM değil); Firebase iOS + APNs kurulana kadar iOS'ta kapat.
- Cila (`html[data-native]`, `saveFile`, klavye `--kb`, iPad sol menü): ana SKILL.md 4b.
- Ad Hoc sayfası kendi sunucunda `/ios` (index.html + manifest.plist + ipa; örnek `ios-ci/yayinla.ps1` (örnek projede), `server/app.js` `/ios` rotası). Sunucu VPS'teyse `yayinla.ps1` sonunda `scp` ile VPS `data/ios/`'a da yükler (`kabuk.ipa` dahil); web güncellemesi `deploy.ps1` ile (`npx vite build` canlıyı güncellemez).

## 10. Native Swift (SwiftUI) + Codemagic
- Taşındı: `yerel-uygulama/references/swiftui-codemagic.md` (XcodeGen, VarguCore, Codemagic kurulumu/API betiği, hat sırası, tuzaklar, altın test, yerel imza yedeği). İmza/sertifika kısmı bu dosyada kalır.

## 11. Yayın sitesi
