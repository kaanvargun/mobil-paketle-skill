# Sekme geçişi hızı (React, alt menülü uygulama)

Kaynak: iki gerçek namaz-vakti uygulaması (2026-12). Şikâyet: "menüler arası geçişte ağır gecikme var" idi. Bu düzeltmeyle 4x yavaşlatılmış CPU'da Kur'an sekmesine geçiş 0,9–1,2 sn'den 0,06 sn'ye indi. Telefonda takılan kare %0.

## Neden yavaş
- `<div key={tab}>{screen}</div>`: her geçişte sekme baştan kuruluyor (Kur'an listesi, profil, 3B sahne).
- Sekmeler bellekte tutulsa bile `screen` öğeleri her çizimde yeniden yaratılıyor, bu yüzden gizli sekmeler de yeniden çiziliyor.
- `display:none` sekmeyi geri gösterince stil ve yerleşim tamamen yeniden hesaplanıyor (büyük sayfada 100–250 ms).
- Geçiş animasyonunda sınıf yeniden takılırken `void el.offsetWidth` ile zorla yerleşim yaptırılıyor.
- Uzun ve opaklıktan başlayan giriş animasyonu (0,4 sn+) gecikme gibi algılanıyor.

## Çözüm (sırayla)
1. **Bellekte tut:** `visited: Set<Tab>`. Her ziyaret edilen sekme ayrı `<div key={tab}>` olur, yalnız aktif olan görünür.
2. **Gizleme biçimi:** `style={{ contentVisibility: 'hidden', height: 0, overflow: 'hidden', pointerEvents: 'none' }}` ve `aria-hidden`. `display:none` KULLANMA. `content-visibility:hidden` çizimi atlar ama stil ve yerleşim önbelleğini tutar, geri dönüş 5–10 kat hızlı olur. IntersectionObserver gizli içerikte "görünmüyor" der, bu yüzden 3B sahne ve animasyonlar kendiliğinden durur (WebGL çizim sayacıyla doğrula).
3. **Gizli sekmeyi boşuna çizme:** her sekmenin öğesini `useMemo` ile yalnız kendi durumuna bağla (`[nav.kuran, due]` gibi). `setNav`'ı kararlı yap: `useMemo(() => (n) => …navLive.current…, [])`. Aksi hâlde kapanış (closure) her çizimde değişir ve memo işe yaramaz.
4. **Kaydırma hafızası:** pencerede `scroll` dinleyicisiyle `scrollOf[tab] = scrollY` tut. Sekme değişince `useLayoutEffect` içinde `scrollTo(0, scrollOf[yeni] ?? 0)`. Aynı sekmeye tekrar dokunulursa başa dön.
5. **Önceden hazırla:** açılıştan ~2,5 sn sonra `requestIdleCallback` ile ağır sekmeleri sırayla `visited`'a ekle. Tembel yüklenen sekmenin kodunu da `import()` ile önden indir. Hazırlanan sekmenin `useLayoutEffect(scrollTo(0,…))` kodu sayfayı oynatır. Bu yüzden ekleme öncesi `scrollY`'yi sakla, App'in `[visited]` layout effect'inde geri yükle (çocuk effect'leri önce çalışır).
6. **Animasyon:** giriş animasyonu ≤0,26 sn, 18 px kayma. Sınıfı yeniden takmak için `offsetWidth` değil şu yolu kullan: sınıfı kaldır, `requestAnimationFrame`'de geri ekle.
7. **Uzun listeler:** satırlara `content-visibility: auto; contain-intrinsic-size: auto 66px`.

## ZORUNLU yan etki kontrolü
Önceden sekmeden çıkınca ekran kapanır, onunla birlikte ses, mikrofon ve film de dururdu. Sekme bellekte kalınca bunlar arkada sürer; açık kalan mikrofon gizlilik hatasıdır.
- `SekmeAktif` context'i: her sekme `<SekmeAktif.Provider value={tb === aktif}>` ile sarılır. `useSekmeGizlenince(fn)` kancası, sekme gizlenince `fn`'i çalıştırır.
- Unmount'ta ses durduran her bileşene aynı temizliği `useSekmeGizlenince` ile de ekle. Bulmak için `grep "new Audio\|getUserMedia\|AudioContext\|\.play()"` ve `useEffect(() => () =>` taramalarını yap.
- Dinleme (konuşma tanıma) modülünde açık dinlemeleri bir `Set` içinde tut, `stopAllListening()`'i sekme değişiminde çağır, `onState(false)` bildir.
- Sekmeyi aşan bilerek çalan ses (ör. Kur'an okuyucu çalar) eskisi gibi kalabilir.

## Ölçüm (tahmin değil)
- Playwright + CDP `Emulation.setCPUThrottlingRate {rate:4}`. Tıklamadan iki `requestAnimationFrame` sonrasına kadar geçen süre = "ilk boya".
- `PerformanceObserver({type:'long-animation-frame'})`: `scripts` toplamı (JS) ve `styleAndLayoutStart`'tan sonrası (stil+yerleşim) ayrı görünür. Darboğaz JS mi çizim mi, buradan anlaşılır.
- JS ise: `vite build --minify false` + CDP `Profiler` ile en çok süren işlevleri listele.
- Telefonda: `adb shell dumpsys gfxinfo <paket> reset`, sekmelere `input tap` ile dokun, sonra `gfxinfo` ile p50/p95 ve takılan kare yüzdesine bak.
