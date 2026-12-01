# Mobil uygulama · Plan 1: Çevrimdışı çekirdek — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Telefonda internetsiz açılan, Levha tasarımında bir uygulama: Karşılama, Yakınımda (yetişir mi + öneri), Kent sayfası, Harita (Türkiye + bölge, ana yollar), Sicil (gittim işaretleme). Sunucu yok, giriş yok.

**Architecture:** `app/` altında Vite + React + TypeScript tek sayfa uygulaması, Capacitor 8 ile iOS/Android'e paketlenir (canlı site yüklenmez). İş mantığı `app/src/domain/` altında saf, test edilen fonksiyonlardır; ekranlar yalnızca bunları çağırır. Kent, saat ve yol verisi derleme anında `app/src/data/` içine JSON olarak gömülür; kullanıcı verisi (gidilen kentler) cihazda Capacitor Preferences'ta tutulur.

**Tech Stack:** Vite 6, React 18, TypeScript (strict), Vitest, Playwright (e2e, mevcut Chromium), Capacitor 8 (`@capacitor/geolocation`, `@capacitor/preferences`), `suncalc` (gün batımı), `@fontsource-variable/google-sans-flex` (yazı tipi uygulamaya gömülü).

**Spec:** `docs/superpowers/specs/2026-11-30-mobil-uygulama-design.md` — taslaklar: https://claude.ai/artifact/Qo2nNwi3sUKMnDxDmMNB64 ("Levha · …" artboard'ları).

**Bu plan dizinin ilkidir.** Sonrakiler (ayrı planlar, sırayla):
- Plan 2 — Gezi planı ve Bugün: tarihli günler, başlangıç noktası, kentler arası yol süresi matrisi (rota servisi + API anahtarı gerekir), Bugün ekranı, Vardım/Çıktım, yerel bildirimler, haritada günün rotası.
- Plan 3 — Sunucu: ayrı Vercel projesi + Postgres, kent/saat verisinin sunucudan güncellenmesi, Google/Apple giriş, eşitleme, hesap silme, yönetim paneli, "saat yanlış" bildirimleri, "bulunduğum yerden" canlı yol süresi.
- Plan 4 — Yayın: ikon/splash, gizlilik/KVKK metinleri, mağaza metinleri, Android kapalı test (12 kişi / 14 gün) ve eşzamanlı iOS yayını, mevcut sitenin "uygulamayı indir" sayfasına dönüşmesi.

## Global Constraints

- Arayüz dili Türkçe; tüm metinler `app/src/copy.ts` içinde, bileşenlerde sabit metin yok.
- S/A/B/C harfleri ve "tabaka" kelimesi arayüzde hiç görünmez. Etiketler: S → "Kaçırılmaz", A → "Öncelikli", B → "Yakınsan uğra", C → "Tamamlayıcı"; toplu adı "Önem".
- Saat hesapları her zaman **Europe/Istanbul** saatinde yapılır, cihazın saat dilimine bakılmaz.
- Son girişi bilinmeyen bir kent için asla "yetişirsin" denmez ve öneride yetişilebilecekler grubuna girmez; "Saat bilinmiyor" gösterilir.
- Gidilen kentler hiçbir zaman önerilmez ve Yakınımda listesinde çıkmaz; Sicil'de ve haritada (soluk, tikli) görünür.
- Çevrimdışı çalışır: hiçbir ekran ağ isteği beklemez; yazı tipi, harita ve yollar uygulamaya gömülüdür.
- Konum yalnızca uygulama açıkken okunur (arka plan konumu yok).
- Levha renkleri `app/src/theme.css` içinde CSS değişkeni: `--levha: #533526`, `--levha-cerceve: #F6EFE8`, `--zemin: #F2EEE6`, `--murekkep: #2A1D16`, `--ikincil: #6B5648`, `--acik: #9EE0A8`, `--sikisik: #F6CF6A`, `--uyari-zemin: #FBE3DC`, `--uyari: #7E2614`. Yazı tipi Google Sans Flex 400/600/800, sayılarda `font-variant-numeric: tabular-nums`. Hiçbir yazı kutusundan taşmaz: düğme ve etiketler `white-space: nowrap`, uzun metin satır kırar; her ekranın e2e testi 390 px genişlikte, Türkçe en uzun kent adlarıyla hiçbir metnin kutusundan taşmadığını doğrular (ortak yardımcı `app/e2e/overflow.ts`: `expectNoTextOverflow(page)`, Task 7 ilk ekranla birlikte yazar).
- Dokunma hedefi ≥ 44 pt; metin kontrastı ≥ 4.5:1. Durum renkle tek başına anlatılmaz, yazıyla da söylenir.
- "Sıkışık" eşiği: vardıktan sonra son girişe (serbest girişte gün batımına) kalan süre, kentin gezme süresinin yarısından azsa.

## Review Focus

1. **Telefonun saat dilimi İstanbul değil** (yabancı turist, ayarı UTC): saatler yine İstanbul'a göre hesaplanmalı. → Task 3 testi.
2. **Kapanış sonrası / gece açılış:** 21:00'de "Yarın 08:30'da açılıyor" demeli, "yetişemezsin" ile bırakmamalı. → Task 4 testi.
3. **Konum izni reddedildi veya konum alınamadı:** uygulama kilitlenmeden il seçimine düşmeli. → Task 8 testi.
4. **Geçici kapanış işaretli kent** (kazı, hava): açık saatte bile "Geçici olarak kapalı" ve önerilmez. → Task 3 ve Task 5 testleri.
5. **Serbest girişli kente gün batımından sonra:** "açık" görünmemeli; gün batımı kısıtı uygulanmalı. → Task 4 testi.

---

### Task 1: Proje iskeleti, tema ve Capacitor

**Files:**
- Create: `app/package.json`, `app/vite.config.ts`, `app/tsconfig.json`, `app/index.html`, `app/src/main.tsx`, `app/src/App.tsx`, `app/src/theme.css`, `app/src/copy.ts`, `app/capacitor.config.ts`, `app/playwright.config.ts`, `app/e2e/smoke.spec.ts`
- Modify: `.gitignore` (ekle: `app/node_modules`, `app/dist`)

**Interfaces:**
- Produces: `npm run dev|build|test|e2e` komutları; `capacitor.config.ts` → `appId: "app.antikkent"` (Plan 4'te mağaza öncesi kesinleşir), `webDir: "dist"`, `server.url` **yok**.
- Produces: `copy.ts` → `export const IMPORTANCE_LABEL: Record<'S'|'A'|'B'|'C', string>`.

- [ ] **Step 1:** `npm create vite@latest app -- --template react-ts`; Vitest, Playwright, `@fontsource-variable/google-sans-flex`, `@capacitor/core@8`, `@capacitor/cli@8`, `@capacitor/geolocation`, `@capacitor/preferences`, `suncalc` ekle. `main.tsx` Google Sans Flex'i ve `theme.css`'i import eder.
- [ ] **Step 2: Failing e2e** — `e2e/smoke.spec.ts`: `test('ağsız açılır')` — `context.route('**/*', r => r.request().url().startsWith('http://localhost') ? r.continue() : r.abort())` ile dış ağı keser, sayfayı açar, `expect(page.getByRole('navigation', { name: 'Ana menü' })).toBeVisible()`, ve `page.on('request')` ile localhost dışına giden istek sayısı `0`.
- [ ] **Step 3:** Çalıştır `cd app && npx playwright test e2e/smoke.spec.ts --trace off` → FAIL (menü yok).
- [ ] **Step 4:** `App.tsx`: dört sekmeli alt menü (`<nav aria-label="Ana menü">`: Yakınımda · Plan · Harita · Sicil; Plan sekmesi bu planda "Yakında" boş durumu gösterir), hash tabanlı basit yönlendirme (`#/yakinimda`, `#/kent/:id`, `#/harita`, `#/sicil`, `#/profil`, `#/karsilama`).
- [ ] **Step 5:** Testi çalıştır → PASS. `npm run build` hatasız.
- [ ] **Step 6:** `npx cap add ios && npx cap add android` (Mac gerekir; ortamda yoksa bu adımı atla ve README'ye not düş), commit: `feat(app): iskelet, tema, Capacitor`.

### Task 2: Kent verisi

**Files:**
- Create: `app/scripts/extract-sites.ts`, `app/src/data/sites.json`, `app/src/data/hours.json`, `app/src/domain/types.ts`, `app/src/domain/sites.ts`, `app/src/domain/sites.test.ts`

**Interfaces:**
- Produces (`types.ts`):
  ```ts
  type Importance = 'S'|'A'|'B'|'C';
  interface Site { id: string; name: string; il: string; region: string; importance: Importance;
    note: string; lat: number; lon: number; visitMinutes: number }
  interface Period { from: string /*MM-DD*/; to: string; open: string /*HH:mm*/; close: string; lastEntry: string }
  interface SiteHours { siteId: string; kind: 'ticketed'|'free'|'unknown'; periods: Period[];
    closedWeekdays: number[] /*0=Pzt*/; exceptions: { date: string /*YYYY-MM-DD*/; closed?: boolean; open?: string; close?: string; lastEntry?: string }[];
    tempClosed?: { note: string }; ticket?: string }
  ```
- Produces (`sites.ts`): `getSites(): Site[]`, `getSite(id: string): Site | undefined`, `getHours(id: string): SiteHours`.

- [ ] **Step 1: Failing test** `sites.test.ts`: `getSites().length === 152`; her kentin `lat/lon` sayısı ve Türkiye sınırında (35.5–42.5, 25.5–45); önem sayıları `{S:20,A:52,B:66,C:14}`; id'ler benzersiz; `getHours('efes').kind` tanımlı (eksik kentler `'unknown'` döner, hata atmaz).
- [ ] **Step 2:** `npx vitest run src/domain/sites.test.ts` → FAIL.
- [ ] **Step 3:** `extract-sites.ts`: kökteki `index.html` içindeki `D` dizisini ve `COORD` nesnesini okuyup `sites.json` üretir. `id` mevcut sitedeki slug kuralıyla aynı (sitedeki id üretimini birebir taşı). `visitMinutes` varsayılanı önemden: S 150, A 90, B 60, C 45 (veri toplama görevinde kent bazında düzeltilir). `hours.json` başlangıçta `[]`.
- [ ] **Step 4:** Test → PASS. Commit: `feat(app): kent verisi`.

### Task 3: Belirli bir gün için saatler

**Files:**
- Create: `app/src/domain/time.ts`, `app/src/domain/hours.ts`, `app/src/domain/hours.test.ts`

**Interfaces:**
- Produces (`time.ts`): `istanbulParts(d: Date): { date: string /*YYYY-MM-DD*/; minutes: number /*gün içi dakika*/; weekday: number /*0=Pzt*/ }` (`Intl.DateTimeFormat` ile `timeZone: 'Europe/Istanbul'`).
- Produces (`hours.ts`): `hoursOn(h: SiteHours, date: string): DayHours` →
  `type DayHours = { state: 'open'; open: number; close: number; lastEntry: number } | { state: 'free' } | { state: 'closed'; reason: 'weekday'|'exception'|'temporary' } | { state: 'unknown' }` (dakika cinsinden).

- [ ] **Step 1: Failing tests:**
  - yaz dönemi `04-01..09-30 08:00–19:30 son 19:00` ve kış dönemi `10-01..03-31 08:30–17:00 son 16:30`: `hoursOn(h,'2026-07-10')` → `{state:'open', open:480, close:1170, lastEntry:1140}`; `'2026-12-01'` → kış değerleri (yıl sonunu aşan dönem doğru eşleşir).
  - `closedWeekdays:[0]` iken bir pazartesi → `{state:'closed', reason:'weekday'}`.
  - `exceptions:[{date:'2026-12-31', lastEntry:'12:00', close:'12:30', open:'08:30'}]` → o gün yarım gün değerleri.
  - `tempClosed` doluyken açık bir günde → `{state:'closed', reason:'temporary'}`.
  - `kind:'free'` → `{state:'free'}`; `kind:'unknown'` → `{state:'unknown'}`.
  - `istanbulParts(new Date('2026-12-01T21:30:00Z'))` → `{date:'2026-12-02', minutes:30, weekday:2}` (test `process.env.TZ='America/New_York'` ile çalışır — Review Focus 1).
- [ ] **Step 2:** Çalıştır → FAIL. **Step 3:** Uygula. **Step 4:** PASS. **Step 5:** Commit `feat(app): saat modeli`.

### Task 4: Yetişir miyim?

**Files:**
- Create: `app/src/domain/travel.ts`, `app/src/domain/reach.ts`, `app/src/domain/reach.test.ts`

**Interfaces:**
- Produces (`travel.ts`): `estimateDrive(from: {lat:number;lon:number}, to: {lat:number;lon:number}): { minutes: number; km: number; approx: true }` — kuş uçuşu (haversine) × 1.35 yol katsayısı, 65 km/sa ortalama; Plan 2/3 gerçek süreyle değiştirir, imza aynı kalır (`approx` o zaman `false`).
- Produces (`reach.ts`): `assessReach(site: Site, hours: SiteHours, now: Date, driveMinutes: number): Reach`
  ```ts
  type Reach =
    | { status: 'ok'|'tight'; arrival: number; deadline: number; deadlineKind: 'lastEntry'|'sunset'; minutesOnSite: number }
    | { status: 'unreachable'; arrival: number; deadline: number; deadlineKind: 'lastEntry'|'sunset'; nextOpen?: { date: string; open: number } }
    | { status: 'closed'; reason: 'weekday'|'exception'|'temporary'; nextOpen?: { date: string; open: number } }
    | { status: 'unknown' }
  ```
  Serbest girişte deadline = `suncalc` ile o günün gün batımı (İstanbul dakikası). `tight`: `minutesOnSite < site.visitMinutes / 2`. Açılıştan önce varılıyorsa `minutesOnSite` açılıştan hesaplanır.

- [ ] **Step 1: Failing tests** (kış saatleri 08:30–17:00, son giriş 16:30; `now` = İstanbul 15:20):
  - `visitMinutes 60`, `now` = 920 (15:20), deadline = son giriş 990 (16:30):
    - 38 dk yol → `ok`, `arrival 958`, `minutesOnSite 32` (32 ≥ 30).
    - 65 dk yol → `tight`, `arrival 985`, `minutesOnSite 5`.
    - 88 dk yol → `unreachable`, `arrival 1008`, `nextOpen.date` ertesi gün, `nextOpen.open 510`.
  - `now` 21:00 → `unreachable` ve `nextOpen` = ertesi gün 08:30 (Review Focus 2).
  - serbest giriş, gün batımı ~17:12 olan bir Aralık günü, `now` 17:30 → `unreachable`, `deadlineKind 'sunset'` (Review Focus 5).
  - saat bilinmiyor → `{status:'unknown'}`; geçici kapalı → `{status:'closed', reason:'temporary'}`.
  - `estimateDrive` Ankara→Gordion için `km` 70–110 aralığında, `approx === true`.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): yetişir mi hesabı`.

### Task 5: Öneri

**Files:**
- Create: `app/src/domain/recommend.ts`, `app/src/domain/recommend.test.ts`

**Interfaces:**
- Consumes: `assessReach`, `estimateDrive`, `getSites`, `getHours`.
- Produces: `recommend(args: { here: {lat:number;lon:number}; now: Date; visited: Set<string>; maxDriveMinutes?: number /*varsayılan 120*/ }): { site: Site; drive: ReturnType<typeof estimateDrive>; reach: Reach }[]`
  Sıra: önce `ok`, sonra `tight`, sonra `unknown`, en son `unreachable`/`closed`; grup içinde puan = `drive.minutes × ağırlık`, ağırlık S 0.5, A 0.75, B 1, C 1.25 (küçük olan önce). Gidilenler ve `maxDriveMinutes` dışındakiler hiç dönmez.

- [ ] **Step 1: Failing tests:** gidilen bir kent sonuçta yok; 30 dk uzaktaki Öncelikli, 50 dk uzaktaki Yakınsan uğra'nın önünde; `unknown` hiçbir zaman `ok` grubundan önce değil; geçici kapalı kent sonuçta varsa `closed` olarak en sonda ve `ok` grubunda değil (Review Focus 4).
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): öneri sıralaması`.

### Task 6: Gidilen kentler (cihazda)

**Files:**
- Create: `app/src/store/visited.ts`, `app/src/store/visited.test.ts`

**Interfaces:**
- Produces: `useVisited(): { visited: Set<string>; mark(id: string, via: 'manual'|'plan'): void; unmark(id: string): void; history: { id: string; at: string; via: 'manual'|'plan' }[] }` — Capacitor Preferences anahtarı `antikkent.visited.v1`; web'de Preferences localStorage'a düşer. Okuma/yazma hatası uygulamayı düşürmez.

- [ ] **Step 1: Failing test:** `mark('efes','manual')` sonra yeniden yüklemede `visited.has('efes')`; `unmark` geri alır; bozuk JSON'da boş küme döner.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): gidilen kentler`.

### Task 7: Levha bileşenleri

**Files:**
- Create: `app/src/ui/LevhaCard.tsx`, `app/src/ui/ReachLine.tsx`, `app/src/ui/TabBar.tsx`, `app/src/ui/ui.test.tsx`

**Interfaces:**
- Produces: `<LevhaCard site drive reach onOpen primaryAction? />` (taslaktaki kahverengi kart: piktogram, ad, `IMPORTANCE_LABEL · il`, sağda dk + km, altta `ReachLine`); `<ReachLine reach />` metinleri: `ok` → "Açık · son giriş HH:mm" ya da "Serbest giriş · X gün ışığı", `tight` → "Sıkışık · son girişe X dk kala varırsın", `unreachable` → "Yetişemezsin · son giriş HH:mm, varış HH:mm", `closed temporary` → "Geçici olarak kapalı", `unknown` → "Saat bilinmiyor". `approx` sürelerin başına "~".
- [ ] **Step 1: Failing tests** (Testing Library): her `Reach` durumu için yukarıdaki metin; kartta "S"/"A"/"tabaka" metni geçmez; birincil düğme yüksekliği ≥ 44px stili.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): Levha bileşenleri`.

### Task 8: Karşılama ve Yakınımda

**Files:**
- Create: `app/src/screens/Karsilama.tsx`, `app/src/screens/Yakinimda.tsx`, `app/src/screens/IlSec.tsx`, `app/src/location.ts`, `app/e2e/yakinimda.spec.ts`

**Interfaces:**
- Produces (`location.ts`): `getHere(): Promise<{lat:number;lon:number;source:'gps'} | {source:'denied'|'unavailable'}>` — `@capacitor/geolocation`, 8 sn zaman aşımı; seçilen il merkezi Preferences'ta `antikkent.il.v1`.
- Consumes: `recommend`, `useVisited`, `LevhaCard`.
- Karşılama yalnızca ilk açılışta (`antikkent.onboarded.v1`); "Konumumu kullan" / "Şimdilik geç, il seçerim".
- Yakınımda: üstte konum etiketi + saat; ilk kart yetişilemeyen bir hedef seçiliyse kırmızı uyarı kutusu ("X'e yetişemezsin…"), sonra `recommend` sonucu; "Yetişebileceklerim / Tümü" filtresi.

- [ ] **Step 1: Failing e2e:** (a) `context.grantPermissions(['geolocation'])` + `setGeolocation({latitude:37.46, longitude:30.59})` ve `page.clock.setFixedTime('2026-12-01T12:20:00Z')` → ilk kartlar arasında "Ariassos" ve "Kremna" var, gidilen olarak işaretlenmiş "Sagalassos" listede yok; (b) konum izni yok → "İl seç" ekranı açılır, "Burdur" seçilince liste dolar (Review Focus 3).
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): karşılama ve Yakınımda`.

### Task 9: Kent sayfası ve yerine öneri

**Files:**
- Create: `app/src/screens/KentDetay.tsx`, `app/src/screens/OneriSheet.tsx`, `app/e2e/kent.spec.ts`

**Interfaces:**
- Consumes: `getSite`, `getHours`, `hoursOn`, `assessReach`, `recommend`, `useVisited`.
- Kent sayfası (taslak "Levha · Kent sayfası"): levha başlık, durum kutusu, 2×2 bilgi ızgarası (Bugün açık / Son giriş / Gezmek için / Bilet — bilinmiyorsa "—"), "Gittim olarak işaretle" (işaretliyse "Gittim · geri al"), yol tarifi düğmesi Google/Apple Haritalar'a koordinatla dış bağlantı (`https://www.google.com/maps/dir/?api=1&destination=lat,lon`), "Saat yanlış mı? Bildir" bu planda `mailto:` değil, devre dışı + "Yakında" (Plan 3).
- Yetişilemiyorsa "Yerine yetişebileceklerini göster" → `OneriSheet` (taslak "Levha · Yerine öneri"); hiç yoksa boş durum metni: "Bu saatte, 2 saatlik yol içinde açık ve gitmediğin başka kent yok."

- [ ] **Step 1: Failing e2e:** yetişilemeyen kentte uyarı ve öneri paneli açılır; "Gittim olarak işaretle" sonrası Yakınımda'ya dönünce kent listede yok.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): kent sayfası ve öneri paneli`.

### Task 10: Harita ve ana yollar

**Files:**
- Create: `app/scripts/build-map.ts`, `app/src/data/turkey.json`, `app/src/data/roads.json`, `app/src/screens/Harita.tsx`, `app/src/domain/projection.ts`, `app/src/domain/projection.test.ts`, `app/e2e/harita.spec.ts`

**Interfaces:**
- `build-map.ts`: `world-atlas@2.0.2` `countries-50m.json`'dan Türkiye (id 792) sınırını, Natural Earth `ne_10m_roads` verisinden Türkiye içindeki `Major Highway` / `Secondary Highway` / `Road` çizgilerini alır; sadeleştirir (≥ 0.01° adım) ve `turkey.json` / `roads.json` olarak yazar (toplam ≤ 400 KB). Kaynak dosyalar repoya girmez; betik indirir.
- Produces (`projection.ts`): `project(lon:number, lat:number, view: {lon0:number;lat0:number;lon1:number;lat1:number;width:number;height:number}): [x:number, y:number]` (Mercator, görünüme sığdırılmış).
- Ekran: ilk açılışta Türkiye geneli + bölge düğmeleri (sayılar `getSites()`'ten) + "Yakınıma git"; bölge görünümünde levha pinleri (önem boyutu), gidilenler soluk + tikli, pine dokununca alttaki levha kart → Kent sayfası. Yakınlaştırma: iki parmak + çift dokunma; SVG `viewBox` dönüşümüyle. Son görünüm Preferences `antikkent.map.v1`.

- [ ] **Step 1: Failing tests:** `project` Türkiye uç noktalarını görünüm kenarlarına eşler (±1px); e2e: harita ekranı ağsız açılır, 152 pin elemanı var, "Akdeniz" düğmesi bölge görünümüne geçer ve "Aspendos" etiketi görünür.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): harita ve ana yollar`.

### Task 11: Sicil ve Profil (girişsiz)

**Files:**
- Create: `app/src/screens/Sicil.tsx`, `app/src/screens/Profil.tsx`, `app/e2e/sicil.spec.ts`

**Interfaces:**
- Consumes: `useVisited`, `getSites`.
- Sicil (taslak "Levha · Sicil"): levha kartta "Gittiğin kentler N / 152" ve dört önem satırı (gidilen/toplam + çubuk), "Kent veya il ara" (etiketli giriş, Türkçe büyük/küçük harf duyarsız: `toLocaleLowerCase('tr')`), son gidilenler listesi + "Geri al". Aramadan bir kente "gittim" işaretlenebilir.
- Profil: "Sicilini kaybetme" kartı bu planda giriş düğmeleri olmadan, "Hesapla eşitleme yakında" metniyle; Ayarlar: Konum izni durumu, Gizlilik (Plan 4 metnine bağlantı yeri).

- [ ] **Step 1: Failing e2e:** "isparta" araması "Adada"yı bulur ("İ" dönüşümü); bir kent işaretlenince sayaç 1 artar ve "Geri al" geri alır.
- [ ] **Step 2–4:** FAIL → uygula → PASS. **Step 5:** Commit `feat(app): sicil ve profil`.

### Task 12: Saat verisinin ilk toplanması

**Files:**
- Modify: `app/src/data/hours.json`, `app/src/data/sites.json` (`visitMinutes`)
- Create: `app/src/data/hours.test.ts`, `app/src/data/KAYNAKLAR.md`

**Interfaces:**
- Consumes: `SiteHours` şeması (Task 2).

- [ ] **Step 1: Failing test** `hours.test.ts`: her kayıt şemaya uyar (`HH:mm`, `MM-DD`, `lastEntry ≤ close`, dönemler yılı boşluksuz kapatır); `kind:'ticketed'` kayıt sayısı ≥ 1; her `siteId` `sites.json`'da var.
- [ ] **Step 2:** Bakanlığın ören yeri sayfalarından (muze.gov.tr) 152 kentin saatlerini topla. Bulunamayan veya çitsiz kentler: bilet kontrolü olmadığı biliniyorsa `free`, emin değilsen `unknown`. Her kaydın kaynağı ve tarihi `KAYNAKLAR.md`'de. `visitMinutes` kent bazında tahmin edilir (bu tahmin olduğu dosyada belirtilir).
- [ ] **Step 3:** Test → PASS. **Step 4:** Commit `data: ilk saat verisi`.

### Task 13: Cihazda doğrulama

**Files:**
- Create: `app/README.md` (komutlar, cihazda çalıştırma, veri betikleri)

- [ ] **Step 1:** `npm run build && npx cap sync`; iOS simülatör ve Android emülatörde uçak modunda aç: Karşılama → Yakınımda → Kent → Harita → Sicil akışı çalışır. (Mac gerekir; Mustafa'nın bilgisayarında yapılır.)
- [ ] **Step 2:** Tüm testler: `npx vitest run && npx playwright test --trace off` → hepsi PASS.
- [ ] **Step 3:** Commit `docs(app): README`.
