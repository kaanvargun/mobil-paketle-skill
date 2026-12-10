# Yeniden kullanılabilir kod kalıpları (Capacitor)

Proje dosyasına bakmadan kopyalanır; adları/renkleri projeye göre değiştir. 

## 1. Android çubuk rengi eklentisi (Java, MainActivity içinde)
```java
@CapacitorPlugin(name = "Bars")
public static class BarsPlugin extends Plugin {
  @PluginMethod public void setColor(PluginCall call) {
    String c = call.getString("color", "#0D1322");
    boolean light = Boolean.TRUE.equals(call.getBoolean("light", false));
    getActivity().runOnUiThread(() -> {
      try {
        Window win = getActivity().getWindow();
        win.getDecorView().setBackgroundColor(Color.parseColor(c));
        WindowInsetsControllerCompat w = WindowCompat.getInsetsController(win, win.getDecorView());
        w.setAppearanceLightStatusBars(light); w.setAppearanceLightNavigationBars(light);
      } catch (IllegalArgumentException ignored) {}
      call.resolve(new JSObject());
    });
  }
}
// onCreate: registerPlugin(BarsPlugin.class) super.onCreate'ten ÖNCE; sonra:
//   EdgeToEdge.enable(this);  // koyu uygulamada: EdgeToEdge.enable(this, SystemBarStyle.dark(TRANSPARENT), SystemBarStyle.dark(TRANSPARENT))
//   decorView.setBackgroundColor(tema); WebView wv = getBridge().getWebView();
//   wv.setVerticalScrollBarEnabled(false); wv.setHorizontalScrollBarEnabled(false); wv.setOverScrollMode(View.OVER_SCROLL_NEVER);
```
JS tarafı (tema değişince çağır; iOS'ta eklenti yok, yalnız simge rengi):
```ts
const Bars = registerPlugin<{ setColor(o: { color: string; light: boolean }): Promise<void> }>('Bars')
const apply = () => {
  const light = document.documentElement.dataset.mode === 'light'
  const color = document.querySelector('meta[name=theme-color]')?.getAttribute('content') ?? (light ? '#EEF2FA' : '#0D1322')
  if (Capacitor.getPlatform() === 'ios')
    import('@capacitor/status-bar').then(({ StatusBar, Style }) => StatusBar.setStyle({ style: light ? Style.Light : Style.Dark })).catch(() => {})
  else Bars.setColor({ color, light }).catch(() => {})
}
apply(); new MutationObserver(apply).observe(document.documentElement, { attributes: true, attributeFilter: ['data-mode'] })
```

## 2. Geri tuşu (pencere → sayfa → arka plan)
```ts
App.addListener('backButton', ({ canGoBack }) => {
  const all = document.querySelectorAll<HTMLElement>('dialog[open], [role="dialog"], [aria-modal="true"]')
  const open = all[all.length - 1]                       // en üstteki
  if (open) {
    if (open instanceof HTMLDialogElement) { open.close(); return }   // sahte Esc yerel <dialog>'u kapatmaz
    ;((document.activeElement as HTMLElement) ?? document.body).dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true, cancelable: true }))
    return
  }
  if (canGoBack && location.pathname !== '/') history.back(); else App.minimizeApp()   // kapatma, arka plana al
})
```

## 3. navigator.share köprüsü + saveFile (Android WebView'da ikisi de yok/çalışmaz)
```js
export const NATIVE = !!window.Capacitor?.isNativePlatform?.();
export const IOS = NATIVE && window.Capacitor?.getPlatform?.() === 'ios';
if (NATIVE) document.documentElement.dataset.native = IOS ? 'ios' : 'android';   // CSS: html[data-native] ...
if (NATIVE && !IOS && !navigator.share) {
  navigator.canShare = (d) => !!d;
  navigator.share = async ({ title, text, url, files } = {}) => {
    const [{ Share }, { Filesystem, Directory }] = await Promise.all([import('@capacitor/share'), import('@capacitor/filesystem')]);
    const uris = [];
    for (const f of files || []) {
      const u8 = new Uint8Array(await f.arrayBuffer()); let s = '';
      for (let i = 0; i < u8.length; i += 0x8000) s += String.fromCharCode.apply(null, u8.subarray(i, i + 0x8000));
      uris.push((await Filesystem.writeFile({ path: 'paylas/' + f.name, directory: Directory.Cache, data: btoa(s), recursive: true })).uri);
    }
    try { await Share.share({ title, text, url, files: uris.length ? uris : undefined, dialogTitle: title || 'Paylaş' }); }
    catch (e) { if (/cancel/i.test(e?.message || '')) throw new DOMException('İptal', 'AbortError'); throw e; }
  };
}
export async function saveFile(file) {              // <a download> iki platformda da çalışmaz
  if (IOS && navigator.canShare?.({ files: [file] })) {   // "Dosyalar'a Kaydet" paylaşım sayfasında
    try { await navigator.share({ files: [file], title: file.name }); return true; } catch (e) { if (e?.name === 'AbortError') return false; }
  }
  if (NATIVE && !IOS) {                                  // Android: Belgeler/<Uygulama>/<ad>-<zaman>.<uzantı> (aynı ada yazılamaz)
    const { Filesystem, Directory } = await import('@capacitor/filesystem');
    const u8 = new Uint8Array(await file.arrayBuffer()), STEP = 3 * 1024 * 1024;   // büyük dosya 3 MB'lık base64 parçalarla
    const b64 = (x, y) => { let s = ''; for (let i = x; i < y; i += 0x8000) s += String.fromCharCode.apply(null, u8.subarray(i, Math.min(y, i + 0x8000))); return btoa(s); };
    const yol = `Uygulama/${file.name.replace(/(\.[^.]*)?$/, '')}-${new Date().toISOString().slice(0, 16).replace(/\D/g, '')}${file.name.match(/\.[^.]*$/)?.[0] ?? ''}`;
    await Filesystem.writeFile({ path: yol, directory: Directory.Documents, data: b64(0, Math.min(STEP, u8.length)), recursive: true });
    for (let x = STEP; x < u8.length; x += STEP) await Filesystem.appendFile({ path: yol, directory: Directory.Documents, data: b64(x, Math.min(u8.length, x + STEP)) });
    return true;
  }
  const a = document.createElement('a'); a.href = URL.createObjectURL(file); a.download = file.name; document.body.append(a); a.click(); a.remove();
  return true;
}
```
Galeriye izinsiz kaydetme (resim/video) için ayrı eklenti: `MediaStore.Images/Video/Audio/Downloads` + `RELATIVE_PATH = Pictures/<App>` + `IS_PENDING 1 → yaz → 0` (Android 10+; eskide Share).

## 4. Klavye (iOS sayfayı küçültmez, Android küçültür)
```js
if (NATIVE && window.visualViewport) {
  const vv = visualViewport, maxH = {};
  const kb = () => {
    const h = Math.max(0, Math.round(innerHeight - vv.height - vv.offsetTop));              // iOS: klavye yüksekliği
    const yon = innerWidth > innerHeight ? 'y' : 'd'; maxH[yon] = Math.max(maxH[yon] || 0, innerHeight);
    document.documentElement.style.setProperty('--kb', h + 'px');
    document.body?.classList.toggle('kb', h > 80 || innerHeight < maxH[yon] - 150);       // Android: o yönün en büyüğünden 150 px+ kısalma
  };
  vv.addEventListener('resize', kb); vv.addEventListener('scroll', kb); addEventListener('resize', kb); kb();
}   // CSS: body.kb alt menü/mini çalar gizli; yazma alanı bottom: var(--kb)
```

## 5. Web öneri kartı (AppPrompt) mantığı
```tsx
const KEY = 'app-onerisi', WAIT = 14 * 864e5, APK = '/indir/uygulama.apk', PKG = 'com.ornek.uygulama'
function detect(): 'android' | 'ios' | null {
  if (document.documentElement.dataset.native) return null                                  // uygulamanın içinde
  if (matchMedia('(display-mode: standalone)').matches || (navigator as any).standalone) return null   // ana ekrandan açılmış
  const ua = navigator.userAgent
  if (/Android/i.test(ua)) return 'android'
  if (/iphone|ipad|ipod/i.test(ua) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1)) return 'ios'
  return null                                                                                // masaüstü: beforeinstallprompt ayrı
}
// "Uygulamada aç": kurulu değilse APK'ya düşer. Aynı alan içi link App Link'i TETİKLEMEZ, intent gerekir.
const intentUrl = (path: string | null) => {
  const fb = `S.browser_fallback_url=${encodeURIComponent(location.origin + APK)};end`
  return path ? `intent://${location.host}${path}#Intent;scheme=https;package=${PKG};${fb}`
              : `intent:#Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;package=${PKG};${fb}`
}
// Göster: 1,5 sn sonra; WAIT içinde kapatıldıysa gösterme; aramada, sohbet içinde (yazma alanını örter), bağlama sayfasında GİZLE.
// Konum: girişte üstte (altta "Başla/Katıl" düğmesini örtmesin), girişten sonra alt sekmenin üstünde (bottom: calc(4.75rem + env(safe-area-inset-bottom))).
// Giriş yapmışsa hesap bağlama kodu: path = `/bagla?k=${(await makeLinkCode()).code}` → uygulamada yeniden kayıt yok.
```

## 6. FCM HTTP v1 gönderimi (Node, bağımlılıksız)
```js
import crypto from 'node:crypto'; import fs from 'node:fs'
const sa = (() => { try { return JSON.parse(fs.readFileSync('data/fcm.json', 'utf8')) } catch { return null } })()  // hizmet hesabı, chmod 600, yalnız sunucuda
let acc = { token: '', exp: 0 }; const b64u = (b) => Buffer.from(b).toString('base64url')
async function accessToken() {
  if (acc.token && Date.now() < acc.exp) return acc.token
  const now = Math.floor(Date.now() / 1000), head = b64u(JSON.stringify({ alg: 'RS256', typ: 'JWT' }))
  const body = b64u(JSON.stringify({ iss: sa.client_email, scope: 'https://www.googleapis.com/auth/firebase.messaging', aud: 'https://oauth2.googleapis.com/token', iat: now, exp: now + 3600 }))
  const sig = crypto.createSign('RSA-SHA256').update(`${head}.${body}`).sign(sa.private_key, 'base64url')
  const r = await fetch('https://oauth2.googleapis.com/token', { method: 'POST', headers: { 'content-type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ grant_type: 'urn:ietf:params:oauth:grant-type:jwt-bearer', assertion: `${head}.${body}.${sig}` }), signal: AbortSignal.timeout(10000) })
  if (!r.ok) throw new Error('FCM jeton ' + r.status)
  acc = { token: (await r.json()).access_token, exp: Date.now() + 50 * 60e3 }; return acc.token
}
/** 'ok' | 'gone' (jeton ölü → DB'den sil) | 'err'. payload: { type, title, body, tag, ... } */
export async function sendFcm(token, p, { urgent = false, ttl = 3600 } = {}) {
  if (!sa) return 'err'
  try {
    const call = p.type === 'call', data = Object.fromEntries(Object.entries(p).filter(([, v]) => v != null).map(([k, v]) => [k, String(v)]))
    const android = call ? { priority: 'HIGH', ttl: '45s' }          // arama: YALNIZ veri, bildirimi uygulamanın servisi kurar
      : { priority: urgent ? 'HIGH' : 'NORMAL', ttl: `${ttl}s`, collapse_key: String(p.tag ?? '').slice(0, 64) || undefined,
          notification: { title: String(p.title ?? 'Uygulama').slice(0, 100), body: String(p.body ?? '').slice(0, 240), tag: p.tag || undefined,
            channel_id: 'mesaj', icon: 'ic_stat_app' /* res/drawable tek renk */, color: '#22D3C5', default_sound: true } }
    const r = await fetch(`https://fcm.googleapis.com/v1/projects/${sa.project_id}/messages:send`, { method: 'POST',
      headers: { authorization: 'Bearer ' + await accessToken(), 'content-type': 'application/json' }, body: JSON.stringify({ message: { token, data, android } }), signal: AbortSignal.timeout(10000) })
    if (r.ok) return 'ok'
    if ((r.status === 404 || r.status === 400) && /UNREGISTERED|not-registered|not a valid FCM registration token/i.test(await r.text())) return 'gone'
    return 'err'
  } catch { return 'err' }
}
```

## 7. Gömülü sayfa (webDir paketli, `server.url` yok) için ağ katmanı
- Köken `https://localhost` (iOS `capacitor://localhost`): çerez çalışmaz. Oturum Bearer anahtarıyla (`x-native: 1` başlıklı girişte gövdede `token`, `localStorage`; WS'te `?token=`), `window.fetch` bir kez sarılıp `/api/...` adresine `API_BASE` eklenir ve `credentials:'omit'`. Sunucu CORS'ta yalnız `https://localhost`, `capacitor://localhost`, `http://localhost` kökenlerini ek olarak kabul eder.
- Gömülü sayfada COOP/COEP başlığı yok: `SharedArrayBuffer`/çok iş parçacıklı WASM tek iş parçacığına düşer.
- Capacitor eklenti nesnesini Promise'ten DÖNDÜRME (`.then` vekili yerel yöntem sanılır, takılır): `{ P }` gibi sarmala.
