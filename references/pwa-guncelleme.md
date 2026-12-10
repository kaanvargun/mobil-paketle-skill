# Ana ekran uygulaması (PWA) kendiliğinden güncellensin

Amaç: "Ana ekrana ekle" ile kurulan web uygulaması her yeni derlemede silinip yeniden yüklenmesin; açınca ya da arka plandan dönünce yeni sürüm gelsin. Bir oyunun web istemcisinde denendi, her web uygulamasına uyar.
Capacitor `server.url` kullanan uygulamada web güncellemesi zaten canlıdan gelir (SKILL.md 0); bu dosya tarayıcı/PWA için, ve `server.url` olsa bile WebView önbelleği eski sayfa tutuyorsa 1-3. adımlar yine işe yarar.

## Sorun 3 ayrı sebepten
1. **Ana sayfa önbellekten açılır:** CDN/sunucu HTML'e `Cache-Control: max-age=14400` yazar. Cloudflare'de "Browser Cache TTL" origin'in `no-cache` başlığını ezer: panelde "Respect Existing Headers".
2. **JS/CSS aynı adla kalır:** `app.js` değişse de adres aynı, tarayıcı eskisini kullanır.
3. **Uygulama kapanmaz, arka planda bekler** (en sık gözden kaçan): ana ekrandan "açmak" sayfayı yeniden yüklemez, eski sayfa hafızadan gelir.
Üçünü birlikte çöz.

## 1) Ana sayfayı her seferinde ağdan al (Service Worker, `sw.js`)
```js
self.addEventListener('install', function () { self.skipWaiting(); });
self.addEventListener('activate', function (e) { e.waitUntil(self.clients.claim()); });
var FRESH = /\/(index\.html|client\.html|manifest\.webmanifest)([?].*)?$/;
self.addEventListener('fetch', function (e) {
  if (e.request.method !== 'GET') return;
  var url = e.request.url;
  if (e.request.mode === 'navigate' || FRESH.test(url)) {
    // fetch(e.request, {...}) YAZMA: mode='navigate' istek RequestInit ile kurulamaz, TypeError atar,
    // catch'e düşer ve yine eski önbellek gelir. URL ile iste:
    e.respondWith(fetch(url, { cache: 'no-store', credentials: 'same-origin' })
      .catch(function () { return fetch(e.request); }));
    return;
  }
  // ... diğer istekler
});
```
Kayıt: `if ('serviceWorker' in navigator) navigator.serviceWorker.register('sw.js');`
`skipWaiting()` + `clients.claim()` yeni sw.js'i beklemeden devreye alır. Tarayıcı `sw.js`'i HTTP önbelleği olmadan kontrol eder; yine de CDN'de `sw.js` ve `manifest.webmanifest` önbelleğini kapat/kısa tut.

## 2) Değişen dosyalara sürüm etiketi (`?v=`)
HTML'de `<script src="app.js?v=__VERSION__"></script>`, `<link rel="stylesheet" href="style.css?v=__VERSION__">`. Derleme betiği `__VERSION__`'ı değişen dosyaların **en yeni değiştirilme zamanıyla** doldurur (derleme saatiyle değil; değişmeyen derleme gereksiz indirme yapmasın):
```python
version = str(int(max(os.path.getmtime(f) for f in files)))
page = open('client.html').read().replace('__VERSION__', version)
```

## 3) Arka plandan dönünce sürüm kontrolü (asıl eksik parça)
```html
<script>
(function () {
  var mine = "__VERSION__", hiddenAt = 0, bar = null;
  function newer() {
    return fetch("index.html?chk=" + Date.now(), { cache: "no-store" })
      .then(function (r) { return r.text(); })
      .then(function (t) { var m = /app\.js\?v=(\d+)/.exec(t); return m && m[1] !== mine ? m[1] : null; });
  }
  function offer() {
    if (bar) return;
    bar = document.createElement("div");
    bar.style.cssText = "position:fixed;left:50%;top:6px;transform:translateX(-50%);z-index:9999;padding:8px 16px;border-radius:10px;background:#6e4518;color:#fff;font:600 16px system-ui";
    bar.textContent = "Yeni sürüm var — dokun, yenile";
    bar.onclick = function () { location.reload(); };
    document.body.appendChild(bar);
  }
  document.addEventListener("visibilitychange", function () {
    if (document.hidden) { hiddenAt = Date.now(); return; }
    var away = hiddenAt ? Date.now() - hiddenAt : 0;
    newer().then(function (v) {
      if (!v) return;
      if (!isBusy() || away > 3 * 60 * 1000) location.reload(); else offer();
    }).catch(function () {});
  });
  function isBusy() { return !!window.appBusy; }   // uygulamaya göre: oyun başladı mı, kaydedilmemiş form var mı
})();
</script>
```
Neden "hep yenile" değil: oyunda oturumu kapatır, formda yazılanı siler; meşgulse yalnız düğme çıkar. 3 dk'dan uzun arka planda kaldıysa oturum zaten düşmüştür, kendiliğinden yenilenir.

## Kontrol listesi
- [ ] `sw.js` navigate istekleri `fetch(url, {cache:'no-store'})` (`fetch(e.request, ...)` değil); `skipWaiting` + `clients.claim` var.
- [ ] Tüm JS/CSS/veri adresleri `?v=__VERSION__`, derleme betiği dolduruyor.
- [ ] `visibilitychange` kontrolü var, `isBusy()` uygulamaya göre ayarlı.
- [ ] `manifest.webmanifest` ve `sw.js` için CDN önbelleği kapalı/kısa.
- [ ] Deneme: derle > telefonda arka plana al > geri aç > yeni sürüm geldi mi (sayfada görünen sürüm numarası/yazı ile).

## Sık hatalar
| Belirti | Sebep | Çözüm |
|---|---|---|
| Ana ekrandan açınca hep eski sürüm | SW `fetch(e.request,{cache})` TypeError > önbellek | `fetch(url, ...)` |
| Yalnız bir dosya eski | O dosyada `?v=` yok | Etiketi ekle |
| Kapatıp açınca bile eski | Uygulama arka planda duruyor | 3. adım |
| Yeni SW devreye girmiyor | `skipWaiting` yok, eski sekme açık | `skipWaiting` + `clients.claim` |
| Telefonda test ederken eski sürüm | Chrome arka plan sekmesi | chrome://inspect ile `location.reload()` |
| Ayar/hesap/veri kayboluyor (ana ekran kısayolu) | Kısayol Brave'den kurulmuş, Brave site verisini temizler | `adb shell dumpsys shortcut \| grep <alan adı>`; Chrome'dan kur |

