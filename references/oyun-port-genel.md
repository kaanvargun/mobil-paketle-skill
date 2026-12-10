# Masaüstü oyunu / uygulaması -> web + mobil port: genel geçer dersler

Kaynak: bir MMO oyununun web+mobil portu (Emscripten/WebGL). Oyuna özel sunucu kurulumu, derleme, `.gr2` animasyon/doku çözümleri BURADA YOK (proje klasöründe). Capacitor sarmalama için ana SKILL.md; PWA güncelleme için `pwa-guncelleme.md`.

## Mimari
- **Tek istemci, katmanlı mobil:** ayrı mobil istemci yapma; mobil davranış bayrakla açılır (sayfa dokunmatikte sanal FS'e `touch.cfg` yazar, betikler `os.path.exists("touch.cfg")` ile bakar). PC'ye dokunulmaz, bakım tek yerde.
- **Mantığı yeniden yazma, düzeni değiştir:** mobil pencereler oyunun pencere nesnesini alıp yeniden yerleştirir; olay işleyicileri oyunun kendi fonksiyonlarına bağlı kalır. Motor değişikliği otomatik ve geriye uyumlu olsun (ör. slot hücresi >=48 px ise ikon hücre/32 oranında büyür; PC 32 px'te etkilenmez).
- **Kaynak yamaları:** orijinale dokunma; yamalar tek betikte ("tam N kez eşleşmeli", eşleşmezse derleme yüksek sesle durur), değişiklik öncesi `*.bak-<konu>` yedeği.
- **Hangi dosya gerçekten kullanılıyor, önce bak:** modül takma adla yüklenebilir (`import x as y`); çapayı yanlış dosyaya koyarsan derleme geçer, mobil düzen gelmez.
- **Pencere yeniden yerleştirilemiyorsa paralel panel:** slot konumları betikte sabitse oyunun penceresini gizle, kendi panelini kur; veri/işlem oyunun fonksiyonlarından, yenileme olaylarını sarıp panele ilet. Düğme yığınlarında oyunun düğmelerine dokunma, büyük düğmeler aynı nesnelerin olay yöntemini çağırsın, durum `IsDown()`'dan; kaydırıcı yerine -/+ adımları.
- **Nesne ömrü:** yalnız motor tarafında yaşayan pencereler Python referansı kaybolunca silinir; parçaları listede tut. Yardımcı nesneler pencere değilse düz `object`. Dokunuşu engellememesi gereken katmanlara `not_pick`.
- **Sayfa-oyun durum kanalı:** tam boy panel açıkken sayfadaki saldırı düğmeleri ve joystick kapanmalı; en basit kanal sanal FS'te dosya (Python yazar/siler, JS 250 ms'de `FS.analyzePath` ile okur).
- **Güvenli bölge:** paneller üst düğme bandı ile alttaki görev çubuğu arasına (burada 48/52 UI px).

## Dokunmatik kontroller
- **Joystick:** sabit 8 yönlü amatör hissettirir. nipplejs "dynamic" gibi: sol altta parmağın değdiği yerde açılır, parmak taşarsa taban izler, ölü bölge ~%18, yön oku + titreşim. **Analog açıyı motora ver** (oyunun yön hesabını bul, tek noktadan açıyla besle; bir ok tuşu basılı tutulur ki her karede yön yenilensin). Açı birimi oyunun kendisininki (örnek oyunda: yukarı 0, sola 90, aşağı 180, sağa 270).
- Kamera/yakınlaştırma kodu dokunuş listesinden joystick parmağını çıkarmalı.
- **Hover yok:** "dokun = seç" + ipucu + büyük işlem çubuğu (Kullan / Taşı / Böl / Sat / Vazgeç); ikinci dokunuş "kullan". Oyun "tıkla-imlece al-tıkla-bırak" mantığındaysa gerçek sürükleme gerekmez.
- **Sürükle-bırak:** "hemen kaydır" (sayfa çevirir) ile "basılı tut + kaydır" (eşyayı alır; 260 ms + titreşim) ayrı hareket olmalı; yoksa her eşya sürüklemeyi yakalar, sayfa kaydırılamaz.
- **Dokunma hedefi en az 8-9 mm** (telefonda ~56-64 UI px). Tüm arayüzü büyütmek sığmaz; pencereleri mobil için yeniden düzenle.
- **Yazı tipi:** web portunda yazı tipleri önceden pişirilir; yalnız pişirilmiş boyutları kullan, Türkçe karakterler (Latin Extended-A) dahil.

## Çok parmaklı dokunma, iPad web (Pocket Guitar dersleri)
- **`click` yetmez:** iPad/iPhone'da ekranda başka parmak varken `click` gönderilmez (çalarken basılan düğme ölü kalır). Eşzamanlı kullanılan düğmeler `touchstart`/`pointerdown` ile.
- **Takılı dokunuş:** `touchcancel`, sekme gizlenme ve sistem hareketinde basılı durumu sıfırla; hayalet dokunuşa zaman aşımı (≈3 sn) koy.
- **Ses açma:** iOS `AudioContext`'i yalnız kullanıcı dokunuşunda açar; kaydırma dokunuş sayılmaz, düğme sayılır. `navigator.audioSession.type='playback'` bağlamdan ÖNCE, sessiz buffer çal, kapalıysa görünür "Ses kapalı" ipucu.
- **Tam ekran:** iPad Safari'de Fullscreen API yok/kısıtlı; ana ekrandan açılmışsa (`standalone`) hiç deneme. Alttan Dock/ana ekran çizgisi hareketi web'den kapatılamaz: etkileşim alanını alt kenardan ≈20 mm içeri al, kesin çözüm iPad Rehberli Erişim (açılışta bir cümleyle söyle).
- **Fiziksel ölçü:** hedef cihaz belliyse dokunma hedefini mm ile hesapla (iPad Pro M4: 1 pt ≈ 0,19 mm; 11" 1210×834 pt, 13" 1376×1032 pt). Parmak aralığı/akor yerleşimi gibi ergonomi kararları milimetreyle, kullanıcının tutuşuna göre (ekran dışa bakan tablet, sol/sağ el) verilir.
- Fiziksel his isteyen kontroller (tel, kaydırıcı, kapı): buton gibi anında tetikleme yerine parmağın gerçek hareketinden türet (yakala, gerer, bırakınca çal). "Ağır/direnç" geri bildirimi gelirse zamanlamayı yapay sabitle değil, harekete bağla.
- Sentetik dokunma testi (Chromium) mantığı doğrular, hissi doğrulamaz: his gerektiren işi gerçek cihaza bırakıldığını açıkça yaz, ama kullanıcıdan test listesi isteme.

## Veri, önbellek, kalıcılık
- Emscripten `--preload-file` paketi önbelleğe alınmaz: `--use-preload-cache` (IndexedDB); her bağlama derlemesi yeni uuid üretir (güncellemede bir kez yeniden iner).
- Kayıt defteri yerine dosya modu + klasörü IDBFS'e bağla (`/persist`): açılışta `syncfs(true)`, 3 sn'de bir ve sayfa gizlenince `syncfs(false)`, `navigator.storage.persist()`.
- Brave'den kurulan ana ekran kısayolu site verisini temizler; teşhis `adb shell dumpsys shortcut | grep <alan adı>`, Chrome'dan kur.
- Cloudflare "Browser Cache TTL" eski sayfayı 4 saat sunar: "Respect Existing Headers" + Service Worker'da `cache:'no-store'`.
- Senkron XHR anlık kopmada dosyayı kalıcı "yok" sayabilir: 4 kez yeniden dene, ağ hatası `status 0` başarı sayılmaz.
- İlk yüklemede kasılma: önemli içeriği önceden indir (prefetch) + CDN önbelleği.

## Başlatma
- **Ekran boyutu oturmadan motoru başlatma:** masaüstü oyunları arayüzü/kamera oranını açılıştaki boyuta göre kurar; sonradan tam ekran/dönüş görüntüyü küçük/kayık bırakır. Telefonda "Başlamak için dokun" kapısı: dokununca tam ekran + yatay kilit; durum 0.7 sn sabit kalınca motor script'ini ekle. Standalone/fullscreen'de kapı kendiliğinden geçer (örnek `webclient/kit/site/client.html` m2wGate/m2wStart).

## Teşhis
- Telefonda canlı hata ayıklama: `adb forward tcp:9222 localabstract:chrome_devtools_remote` + tek sekmeye doğrudan CDP WebSocket `Runtime.evaluate` (Puppeteer `connect`+`pages()` arka plandaki uyuyan sekmelerde takılır); konsolu dosyaya kaydet; ekran `adb exec-out screencap -p`.
- Cihazdaki dosyayı çek: `FS.readFile` > base64 > CDP. Çalışma anı hata ayıklama bayrağı: sanal FS'te dosya oluştur (`/m2w_pose_log`), kısa süre sonra kapat.
- Başsız test betiği adımları: `wait, click, tap, key, hold:Tuş,ms, type, js:ifade, shot`; kalıcılık testi için kalıcı tarayıcı profili, `M2W_TOUCH=1` dokunmatik taklidi (`tools/browser/play.js`).
- Her yeni istemcide varlık biçimlerini yeniden say ("tüm korpus eski biçim" ölçümü başka istemcideydi, yanlış çıktı). Doku mip boyutu: 4x4 blok sayısı x blok baytı (lineer boyut >> 2*seviye taşma yapar).
- Kaynak: nipplejs (dynamic/follow/threshold referansı).
