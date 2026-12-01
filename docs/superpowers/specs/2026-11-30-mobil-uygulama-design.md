# Antik Kent mobil uygulaması — tasarım

Tarih: 2026-11-30 · Sahibi: Mustafa · Durum: onay bekliyor (soruların cevapları işlendi)

## Amaç ve neden

Bugün `index.html` tek dosyalık bir statik site: 152 Anadolu antik kenti dört öneme
ayrılmış, arama/filtre, ziyaret işaretleme, d3 ile çizilmiş bir Türkiye haritası ve
pinlere sırayla dokunarak kurulan basit bir rota. Ziyaret işaretleri yalnızca o
tarayıcının localStorage'ında duruyor.

Mustafa bunu App Store ve Play Store'da yayınlanan bir uygulamaya çevirmek istiyor.
Hedef kitle: **onun gibi gezginler**. Uygulama iki anda kullanılıyor:

1. **Evde gezi planlarken.**
2. **Yoldayken**, bulunduğu yere yakın antik kentleri keşfederken.

Yolda karar verirken gezginin asıl sorusu: *"Şu an çıksam, kapanmadan yetişir miyim ve
orada ne kadar vaktim olur?"* Uygulamanın merkezi bu soruya tek bakışta cevap vermek.

Proje **özel (private)** ilerleyecek; açık kaynak hedefi kaldırıldı.

## Hedefler

- **Yakınımda:** konuma göre kentleri listeler; her kent için gerçek sürüş süresi,
  açık/kapalı durumu, son giriş saati ve "vardığında ne kadar gezebilirsin".
- **Öneri:** hedeflenen kente yetişilemiyorsa, gerçekten yetişilebilecek kentleri önerir.
  Sıralama: (1) son girişten önce, gezme süresine yetecek kadar erken varılabilenler;
  (2) öneme göre (Kaçırılmaz > Öncelikli > Yakınsan uğra > Tamamlayıcı), mesafeyle dengeli;
  (3) ziyaret edilen kentler **hiçbir zaman önerilmez** (Mustafa'nın kararı).
- **Gezi planı:** geziyi günlere böler; her güne kentler eklenir; uygulama sırayı yol
  süresine göre önerir, kullanıcı sürükleyerek değiştirir. Her gün için zaman çizelgesi
  (çıkış saati, yol, gezme süresi, son giriş kontrolü); son girişten sonra varılan bir durak
  plan aşamasında uyarılır.
- **Gün içi takip:** "Bugün" ekranı planın neresinde olunması gerektiğini, ileride/geride
  olunduğunu gösterir. Geride kalınca etkilenen durak için iki seçenek sunar: *yerine
  yetişebileceğin bir kent öner* (öneri motoru) veya *yarına al*.
- **Gittiklerini işaretleme (Sicil):** kullanıcı bir kenti "gittim" diye işaretleyebilir:
  kent kartından/detayından elle, ya da plandaki durakta "Çıktım" dediğinde otomatik
  (geri alınabilir). Gidilen kentler Yakınımda listesinde ve önerilerde çıkmaz; Sicil
  sekmesinde ve haritada görünür. Mevcut sitedeki ilerleme görünümü Sicil'e taşınır.
- **Hesap opsiyonel:** uygulama girişsiz çalışır; Google veya Apple ile giriş yapınca
  cihazdaki veri (ziyaretler, planlar) hesaba bağlanır ve cihazlar arasında eşitlenir
  (Dietpair'deki anonim → hesap modeli).
- **Çevrimdışı çalışır:** plan, kent bilgileri, saatler ve kentler arası yol süreleri
  telefonda. Dağ yollarında çekim olmadan plan açılır ve takip edilir.

## Hedef dışı (şimdilik)

- Kullanıcıların kent eklemesi, yorum/fotoğraf paylaşımı, sosyal özellikler.
- Uygulama içi navigasyon: yol tarifi Google/Apple Haritalar'a devredilir.
- Arka planda konum takibi.
- Web veya masaüstü sürüm: uygulama **yalnızca telefonda** (Mustafa'nın kararı). Plan da
  telefonda yapılır. Mevcut `index.html` sitesi uygulama yayınlanınca "uygulamayı indir"
  sayfasına çevrilir *(Claude'un kararı)*.
- Ödeme / abonelik.
- Türkiye dışı kentler.

## Başarısızlık sayılacaklar (çalışsa bile)

- Çekim yokken planın veya kent bilgisinin açılmaması.
- Yanlış "yetişirsin" demesi: kullanıcıyı kapalı bir kapıya göndermek güveni bitirir.
  Belirsizlikte temkinli taraf seçilir (ör. yol süresi tahminse "yaklaşık" yazılır,
  sınırda kalan durumlar "sıkışık" diye işaretlenir).
- Apple'ın "ince web sarmalayıcı" (4.2) veya önceki Dietpair retlerindeki gibi bir
  sebeple mağazadan dönmesi.
- Kullanıcıyı S/A/B/C gibi açıklama gerektiren kodlarla karşılamak.

## Kısıtlar

- Mustafa'nın Apple ve Google geliştirici hesapları var; daha önce Dietpair'i
  (`msalihdamlibag/kalori-app`) iki mağazaya çıkardı. Sunucu ve veritabanı altyapısı hazır.
- Dietpair'in belgelerindeki mağaza dersleri geçerli (`docs/CAPACITOR.md`,
  `docs/STORE-*.md` o depoda): hesap silme zorunluluğu (Apple 5.1.1(v)), Google girişi
  varsa Sign in with Apple da olmalı ve düğmesi Apple'ın tasarımında kalmalı (4.8),
  açılış hiçbir ağ isteğini sonsuza kadar beklememeli (2.1(a) reddi), gizlilik etiketi /
  Data safety cevapları, KVKK aydınlatma metni.
- Konum, kişisel veri. Konum cihazda kullanılır; "bulunduğum yerden" yol süresi için
  sunucuya giden koordinat saklanmaz ve gizlilik metninde belirtilir.
- Arayüz dili Türkçe; İngilizce sonra eklenebilecek şekilde metinler tek yerde tutulur.

## Yaklaşımlar

Üç yol değerlendirildi; belirleyici şart **çevrimdışı çalışma** oldu.

| Yaklaşım | Artısı | Eksisi |
|---|---|---|
| 1. Dietpair'in birebir kopyası: Next.js Vercel'de, Capacitor kabuğu canlı siteyi yükler (`server.url`) | Bilinen yapı, tek deploy her şeyi günceller | Kabuk her açılışta internete muhtaç; Dietpair'de bu yüzden `offline.html` yaması gerekti ve bir ret yaşandı. Çekimsiz yerde plan açılmaz. |
| **2. Capacitor, arayüz uygulamanın içinde paketli (seçilen)** | İnternetsiz açılır; sunucu tarafı Dietpair'deki gibi; native eklentiler hazır; 4.2 riski yok | Arayüz değişikliği mağaza sürümü ister (veri değişikliği istemez) |
| 3. React Native / Expo | En native his, harita/arka plan işleri kolay | Mustafa için yeni yapı, mevcut web kodu tekrar kullanılamaz; ihtiyaçlar 2. yolla karşılanıyor |

**Seçim: 2.** Mustafa önerilen yolu onayladı.

## Karar verilmiş "nasıl"lar

### Uygulama yapısı
- Arayüz React ile yazılır, statik olarak derlenip Capacitor ile iOS/Android
  uygulamasına paketlenir. Kabuk canlı siteyi **yüklemez**.
- Sunucu tarafı **Dietpair'den tamamen ayrı yeni bir Vercel projesidir** (ayrı veritabanı,
  ayrı Google/Apple OAuth kimlikleri ve bundle ID, ayrı gizlilik/KVKK metinleri ve yönetim
  paneli; Mustafa'nın kararı). Kod yapısı Dietpair'deki deseni izler: Vercel üzerinde API, Postgres, Auth.js ile
  Google + Apple girişi (native giriş sayfaları, Dietpair'deki `*-native` sağlayıcı
  çözümü), hesap silme.
- Capacitor eklentileri: konum (yalnızca uygulama açıkken), yerel bildirimler, native
  Google/Apple girişi.

### Veri
- **Kentler:** ad, il, bölge, önem, kısa not, koordinat (bugün `index.html` içindeki `D`
  dizisi ve `COORD` nesnesi) + yeni alanlar: ziyaret saatleri (yaz/kış dönemleri, açılış,
  kapanış, **son giriş**), serbest giriş mi, tahmini gezme süresi (ör. Efes 3 sa, küçük
  kent 45 dk), bilet bilgisi.
- Kent verisi ve saatler **sunucuda** tutulur, uygulama açılışta (bağlantı varsa)
  günceller ve telefonda saklar. Saat değişikliği mağaza sürümü gerektirmez.
- İlk veri toplama: 152 kentin saatleri Bakanlığın yayınladığı ören yeri saatlerinden
  (muze.gov.tr) toplanır. Çitsiz / bilet kontrolü olmayan kentler "serbest giriş" olarak
  işaretlenir; bunlar için kısıt gün ışığıdır (gün batımı cihazda hesaplanır).
- Saat modeli iki mevsimden fazlasını taşır *(Claude'un kararı)*: haftalık kapalı gün(ler),
  özel gün istisnaları (bayram arifesi yarım gün vb.) ve geçici kapanış (kazı, hava)
  bayrağı + notu.
- **Eksik veya belirsiz saat** *(Claude'un kararı)*: uygulama boşluklarla yayınlanabilir.
  Son girişi bilinmeyen bir kent "Saat bilinmiyor" etiketiyle listede kalır ama hiçbir
  zaman "yetişirsin" denmez ve öneri motorunda yetişilebilecekler grubuna girmez.
  İlk veri toplamayı Claude yapar; gezme süreleri Claude'un tahminidir ve panelden düzeltilir.
- **Bakım:** Mustafa bir yönetim panelinden saatleri ve kent bilgilerini günceller
  (yılda iki dönem geçişi, ara sıra ücret değişikliği). Kullanıcılara kent sayfasında
  "saat yanlış" bildirme düğmesi; bildirimler panelde listelenir.
- **Kentler arası yol süreleri** bir kez hesaplanıp saklanır (152 kent ≈ 11.500 sıralı
  çift; simetrik varsayımla yaklaşık yarısı) ve uygulamaya kent verisiyle birlikte iner.
  Plan yaparken API çağrısı yapılmaz.
- **Konum ve ilk kente süre:** bkz. "Gezi günleri ve Bugün ekranı".
- **"Bulunduğum yerden" süre:** bağlantı varsa kendi sunucumuz üzerinden bir rota
  servisine sorulur (API anahtarı sunucuda kalır). Bağlantı yoksa kuş uçuşu mesafe bir
  katsayıyla çarpılıp "yaklaşık" diye gösterilir.
- **Kullanıcı verisi:** ziyaret işaretleri ve gezi planları önce cihazda tutulur;
  girişliyse sunucuyla eşitlenir. Mevcut sitedeki localStorage ziyaret verisinin
  uygulamaya taşınması gerekmez (site ve uygulama farklı ortamlar).

### Gezi günleri ve "Bugün" ekranı *(Claude'un kararı)*
- Her gezi gününün **gerçek bir tarihi** ve bir **başlangıç noktası** vardır (otel/adres
  seçilir ya da "o anki konumum"). Mevsimsel saatler, haftalık kapalı günler, gün batımı ve
  bildirimler bu tarihe göre hesaplanır. Başlangıç noktasından ilk kente süre, plan
  kaydedilirken (bağlantı varken) bir kez hesaplanıp saklanır; çevrimdışı oluşturulursa
  "yaklaşık" tahmin kullanılır ve bağlantı gelince düzeltilir.
- "Bugün" ekranı nerede olunduğunu şöyle bilir: uygulama açıldığında **bir kez GPS**
  okunur; kullanıcı bir kentin yakınındaysa (ör. 1 km) o durakta sayılır. Varış saati ilk
  bu tespitle kaydedilir. Ayrıca her durakta elle **"Vardım" / "Çıktım"** düğmeleri vardır
  ve GPS'i ezer. Konum izni yoksa yalnızca elle işaretleme ve saat kullanılır.
- İleride/geride hesabı: son işaretlenen varış/çıkışa göre kalan durakların tahmini
  saatleri yeniden hesaplanır. Geride kalınınca yerel bildirimler yeni saatlere göre
  yeniden kurulur (uygulama açıldığında).

### Bildirimler
- Arka plan konumu yok. Gün içi uyarılar ("Aspendos'a yetişmek için 20 dk içinde çık")
  **plana göre önceden kurulan yerel bildirimlerdir**; plan değişince yeniden kurulur.

### Dil ve isimlendirme
- S/A/B/C harfleri ve "tabaka" kelimesi arayüzde görünmez; yerine anlamları yazılır:
  **Kaçırılmaz** (S), **Öncelikli** (A), **Yakınsan uğra** (B), **Tamamlayıcı** (C).
  Dördünün toplu adı **"Önem"** ("Öneme göre sırala"). Harfler yalnızca veride/kodda kalır.

### Görsel yön: "Levha"
Taslaklar: https://claude.ai/artifact/Qo2nNwi3sUKMnDxDmMNB64 (Levha · Yakınımda ve
Levha · Bugünün planı artboard'ları). Mustafa üç yön arasından bunu seçti; mevcut sitenin
görünümü kullanılmayacak.

- Türkiye'de yolda herkesin tanıdığı **kahverengi turistik yol levhalarından** çıkar.
  Her kent bir levha kartı: kahverengi zemin (#533526 civarı), içte beyaz çerçeve,
  beyaz sütun piktogramı, iri kent adı, sağda iri süre ("38 dk") ve altında km.
- Zemin açık ve sıcak kırık beyaz (#F2EEE6 civarı): güneş altında okunurluk için.
- Yazı ailesi: Google Sans Flex (değişken), 400/600/800; sayılar tablo rakamı. Hiçbir
  yazı kutusundan taşmaz: düğmeler tek satır (`white-space: nowrap`), uzun metin satır kırar.
- Durum renkleri levha üzerinde: yeşil = açık / serbest giriş, sarı = sıkışık,
  kırmızı (açık zeminde uyarı kutusu) = yetişemezsin. Renk tek başına anlam taşımaz,
  her durum yazıyla da söylenir.
- Plan ekranı: duraklar gri asfalt şerit ve kesik beyaz orta çizgiyle bağlanır; geçilen
  durak üstü çizili, bulunulan durak levha kartı, sorunlu durak kırmızı halka + iki eylem.
- Alt menü: Yakınımda · Plan · Harita · Sicil.
- Dokunma hedefleri ≥44 pt; metin kontrastı ≥4.5:1.

### Harita
- **İlk açılış:** Türkiye'nin tamamı; 152 kent gerçek koordinatlarında küçük levha kareleri,
  boyut ve ton öneme göre. Altında bölge düğmeleri (sayılarıyla) ve "Yakınıma git".
  Sonraki açılışlar son bırakılan yerden; gezi sürerken bulunulan bölgeden açılır.
- **Ana yollar** (Mustafa onayladı): Natural Earth yol verisi (kamu malı), Türkiye için
  sadeleştirilip uygulamaya gömülür, çevrimdışı görünür. Genel bakışta soluk ve ince,
  bölge yakınlığında daha belirgin. Tam sokak haritası / OSM karoları yok.
- Günün rotası, plan yapılırken rota servisinden alınan çizgiyle ana yolların üstünde koyu
  gösterilir (çizgi yol süresiyle birlikte saklanır).
- Gidilen kentler haritada soluk ve tikli görünür.

### Yayın
- iOS ve Android **aynı anda** yayınlanır (Mustafa'nın kararı). Google, kişisel hesapta yeni
  uygulama için yayından önce en az 12 test kullanıcısıyla 14 günlük kapalı test istiyor;
  bu yüzden Android kapalı testi, ilk çalışan sürüm hazır olur olmaz başlatılır ve iOS
  yayını Android'in üretime açılabileceği güne göre ayarlanır.

## Builder'a bırakılanlar

- Arayüz çatısı (Vite + React veya Next.js statik çıktı), durum yönetimi, cihazda
  saklama (SQLite / IndexedDB / Preferences) seçimi.
- Rota servisi seçimi (Google Routes, OpenRouteService, Mapbox vb.), maliyet
  karşılaştırmasıyla; ön hesaplama betiği.
- Öneri sıralamasının ağırlıkları ve "sıkışık" eşiği (başlangıç önerisi: varıştan son
  girişe kalan süre, gezme süresinin yarısından azsa sıkışık).
- Harita sekmesinin çizim tekniği (SVG/canvas veya vektör harita kütüphanesi), aşağıdaki
  "Harita" kararlarına ve Levha diline uyduğu sürece.
- Kent detay sayfası, onboarding, ayarlar, giriş ekranlarının tasarımı (Levha dilinde).
- Yönetim panelinin biçimi (Dietpair'deki `/admin` deseni örnek alınabilir).
- Depo düzeni: uygulamanın bu depoda mı ayrı bir depoda mı yaşayacağı. Proje özel
  ilerleyecek; bu depo şu an GitHub'da herkese açık, private yapılması Mustafa'ya kalmış.
