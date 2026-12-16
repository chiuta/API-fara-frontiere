# API fără frontiere — qabul istasyonı · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Soñki yañılama:** 2026-11-22

**Vaziyet:** muvazzat (2.0.1). 52 widget; üçünci taraf API'lerniñ erişilebilirligi kafalet berilmey ve aqiqiy serverlerde teşkerilmedi.

**Oflayn:** qısmen. Arayüz, 5 yerli alet ve Request lab (soram laboratoriyası) birinci ziyaretten soñ oflayn açıla (service worker); 47 API kartı şebeke bağlantısını talap ete ve menbası ile ancaq tuğmeni basqan soñ aloqağa kire (3 baş istasyon ancaq razılıq berginiz soñ).

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

52 widgetli bir HTML dosyası (47'si umumiy API'ler üzerinden — hava, uzay, sanat, kitaplar, valyuta kursları, parol teşkerüvi ve ilâh. — ve 5'i oflayn çalışqan yerli yardımcı alet), hesapsız, öz telemetriyasız ve öz serversiz.

**Canlı ilâve:** https://chiuta.github.io/API-fara-frontiere/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

"İstasyonlardan" ibaret bir indeks sayfası: er bir kart bedava bir umumiy API'ni doğrudan brauzeriñizden soray ve netice köstere. Müellif tarafından yürsetilgen araçı server yoq. Şu serianıñ oflayn ilâvelerinden farqlı olaraq bu ilâve malümatnı köstermek içün **internet talap eter**: dosyanıñ ózü malümat degil, ancaq arayüzni ihtiva eter.

52 widget 16 kategoriyada toplanğan: Hava ve Muhit, Uzay, Hayvanlar, Sanat ve Medeniyet, Eglence, Musiqi, Aşamaq-İçmek, Finans ve Kripto, Memleketler ve Coğrafiya, Sözler ve Bilgi, Mizah ve İlham, Emniyet, Sağlıq, Kimlik ve Sına Malümatı, Yaratuv ve Yardımcı Aletler, Yerli · şebekesiz.

## İmkânlar

Kodda ve taqlit (mock) cevaplarnen yapılğan avtomatik sınavlarda teşkerildi (teşkerüv vaqtında tış şebekeni qullanamadım):

- **2.0.0'da yañı — Request lab (başlıqtaki ⚗ tuğmesi):** yerli saqlanğan GET soram kolleksiyaları, `{{name}}` deñişkenli muhitler, cevap teşkerüvleri (vaziyet, vaqıt, JSON yolları, türler, qıyaslamalar, ihtiva eter), çıqarılğan qıymetlerniñ soñraki soramnı beslegen zincirleme çalıştırmalar, evelki çalıştırmanen qıyaslama, JSON ve cURL (ancaq GET) içke/tışqa aktarma. Soramlar ancaq CSP tarafından allaqaçan izin berilgen hostlarğa kete bilir (yañı host yoq); ne başlıq, ne de gövde yiberilmey. OpenAPI içke aktarma bu versiyada yoq.
- Qıdırma (diakritiklerge duyarsız), kategoriya ve sevgenler boyunca süzgüç (★, yerli saqlana) ile 52 kart (47 onlayn + 5 yerli).
- Er soramnıñ 12 san. vaqıt aşımı bar; hata olğanda kart sebepni köstere (şebeke yoq, vaqıt aşıldı, HTTP nnn) ve "Tekrar sına" tuğmesini bere. Soram devam etkende soram tuğmesi söndürilgen; saalarda Enter soramnı başlata.
- API'lerden alınğan malümat köstermezden evel escape etile; tış bağlantılar ancaq `http(s)` olsa qabul etile.
- "Zarar körgen parol mı?": SHA-1'ni yerli esaplay ve haşnıñ ancaq ilk 5 işaretini Have I Been Pwned'ge yibere (k-anonimlik); parol brauzerden asla çıqmay.
- **Yerli · şebekesiz** (soramsız, oflayn çalışa): parol yaratıcı (`crypto.getRandomValues`, meyilsiz, taqmin entropiya), UUID v4, metin haşı (SHA-256/384/512, SHA-1, Web Crypto — emin kontekst kerek), Unix vaqtı ↔ tarih, Base64 UTF-8; "Kopiyala" tuğmesi.
- **Oflayn:** bağlantı olmağanda bir ihtar çubuğı (yerli kartlarğa qısqa yol ile); şebeke hatasında/vaqıt aşımında kart, hatanıñ astında yerli olaraq metin kibi saqlanğan soñki muvaffaqiyetli netice köstere (ihtiyariy, Sazlamalardan söndürilip silinebile; "Zarar körgen parol mı?", "IP adresim" ve yerli kartlar içün saqlanmay).
- İhtiyariy NASA açqıçı (Sazlamalar ⚙), kelişken olaraq `DEMO_KEY`.
- Qara/yaruq tema, Sazlamalar, "Menbalar ve atıflar".

## Qullanıcı rehberi

1. Sayfanı açıñız. İlk ziyarette hiç kimse bilen aloqağa kirilmey: bir çubuq 3 baş istasyonnıñ (Şimdiki hava, NASA Künniñ Resimi, ISS) özü yüklenip yüklenemeycegini soray. Cevabıñız esinde tutula ve Sazlamalar ⚙'dan deñiştirile bile; ret etseñiz, bu kartlar ancaq tuğmelerini basqanıñızda yüklene.
2. Yuqarıdaki saada bir kart qıdırıñız yaki süzgüç çubuğından bir kategoriya saylañız.
3. Bar ise kartnıñ saasını (şeer, isim, kod ve ilâh.) toldurıñız ve **Al**'ğa (yaki Enter'ge) basıñız.
4. "Signal yoqaldı" çıqsa, **Tekrar sına**'ğa basıñız yaki soñra sınañız: üçünci taraf menbalar erişilmez olabile yaki soram sayısını sıñırlay bile.
5. Sevgen kartlarıñıznı ★ ile işaretleñiz, olar öz kategoriyasında birinci çıqsın.
6. Sazlamalar ⚙'da öz NASA açqıçıñıznı (bedava, api.nasa.gov'dan) saqlap ve avtomatik yüklemeni söndire bilesiñiz; "Menbalar ve atıflar" temin etkenlerni cedvelge çıqara.

## Mahremiyet ve şebeke

- **Yerli saqlav (`localStorage`):** `aff_theme` (tema), `aff_favs` (sevgenler), `aff_nasa_key` (NASA açqıçı, saqlasañız açıq metin olaraq), `aff_auto_hero` (avtomatik yükleme), `aff_last` (kartlarnıñ soñki neticesi, metin olaraq, er kart içün en çoq 600 işaret) ve `aff_keep_last` (onı saqlav tercihi). Cookie, `sessionStorage` yaki IndexedDB qullanılmay. Saqlav bloklanğan olsa (hususiy rejim), ilâve onsız çalışa.
- **Açılğanda, siz razılıq bergenge qadar hiç bir menba bilen aloqağa kirilmey.** Bir razılıq çubuğı 3 baş istasyonnıñ özü başlap başlamayacağını soray; ancaq "Ebet, avtomatik olaraq" cevabından soñ (yaki bu tercihni Sazlamalarda saqlasañız) bu menbalar er açılışta aloqağa kire: `geocoding-api.open-meteo.com` ve `api.open-meteo.com` ("Şimdiki hava" kartındaki şeer, kelişken olaraq Bükreş), `api.nasa.gov` (açqıçıñız yaki `DEMO_KEY`; ve `apod.nasa.gov`'dan resim) ve `api.wheretheiss.at`. Siz cevap bermezden evel ve "Hayır"dan soñ açılışta hiç bir soram yibermeyle (`tests/consent.test.mjs` içinde sınaldı, şebeke bloklanğan).
- **Diger bütün kartlar menbası ile ancaq kartnıñ tuğmesini basqanıñızdan soñ aloqağa kire.** Yazğanıñız (şeer, isim, KDV numerası, VIN, ştrixkod, QR kod içün metin ve ilâh.) şu menbağa yiberile; QR kod içün metin `api.qrserver.com`'ğa kete.
- Aloqağa kirilgen er menba IP adresiñizni köre. Soramlar cookie'siz ve Referer başlığısız yiberile.
- Sayfada bir `Content-Security-Policy` (meta) bar; ilâvenıñ öz skripti SHA-256 haşı ile izin etile (`script-src` içinde `'unsafe-inline'` yoq) ve `connect-src` domenler cedveli: `connect-src` kod çağırğan hostlarnı tam ihtiva eter (envanter ile teşkerildi). Resim cedveli (`img-src`) ayrıca API cevaplarında resimler körsetilgen hostlarnı da ihtiva eter (meselâ `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); olar şebeke erişimi olmadan tasdıqlanamadı.
- API hostları: open-meteo (3 alt domen), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Brauzer izinleri: yoq.

## Sıñırlar ve ihtarlar

- İlâvenıñ API'ler üzerinde kontrolü yoq: olar çökebilir, formatını deñiştire bilir, soram sayısını sıñırlay bilir yaki eskirgen malümat qaytara bilir. Sına muhitinden olarnıñ er birisiniñ erişilebilirligini, CORS'nı, açqıçlarnı yaki cari sıñırlarnı teşkere almadım; er temin etkenniñ şartları doğrudan menbasında közden keçirilmeli. Zayıf/teşkerilmegen olaraq belli: Open Notify (ancaq HTTP, emin degil), SpaceX-API (cemaat malümatı, eskirgen ola bile), NumbersAPI, disease.sh (arhiv), CoinGecko ve ipapi.co (açqıçsız erişimde sıñırlar), TheMealDB/TheCocktailDB (umumiy sına açqıçı).
- Widgetlerdeki malümat malümat maqsadlıdır. **Derman etiketi (FDA):** metin inglizce, ancaq ABD mahsulatı içün; tıbbiy tavsiye degil ve doktor yaki dermanşınasnıñ yerine keçmey. **Valyuta kursı, kripto valyutalar, KDV:** maliye tavsiyesi yaki resmiy tasdıq degil. **İsimden taqmin:** istatistik taqdir, çoqusı yañlış; insanlar aqqında qararlar içün qullanmañız.
- NASA, muzeyler, TVmaze ve ilâh. resimleri telif aqqına yaki öz lisenziyalarına tâbi ola bile; NASA kartı berilgen olsa kredit'ni köstere. İlâvedeki "Menbalar ve atıflar"nı kör'ñiz.
- "Chuck Norris Fakti" widgeti üçünci taraf API'den alınğan abes şaqalarnı köstere ("explicit" kategoriyasından saqlanıla, süzgüç kafalet berilmey).
- Aqiqiy serverler bilen degil, taqlit cevaplarnen ve şebeke bloklanğanda teşkerildi. Bu versiya ne bir aqiqiy API serverinde sınalmadı ve olarnıñ erişilebilirligi aqqında ne bir iddia yapmay.

## Yerli / oflayn çalıştırma

`index.html` dosyasını endiriñiz ve brauzerde açıñız. Arayüz internetsiz başlana, amma kartlar malümatnı ancaq internet bağlantısı bilen köstere.

## Tarih / Deñişiklikler jurnalı

- 2.0.1 — 2026-10-27: vesiqalar kod bilen tizildi (3 baş istasyon yüklenmezden evel razılıq, allaqaçan icra etilgen edi), yañı `tests/consent.test.mjs`, Vaziyet / Oflayn satırları. Tafsilât CHANGELOG.md içinde.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: tuş maqsadları ve eñ kiçik metin ölçüsi

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 tekrar, clickjacking'ge qarşı qorçalav

### 1.2.1 — 2026-10-22
- Sayfa başlığı (document.title) endi rumınca soñekni saqlamaq yerine arayüz tilini taqip ete.

### 1.1.0 — 2026-10-14
- Zapas nusqa ve malümat işaretleme (fff-kit).

### 2026 senesi oktâbrniñ 12'si — versiya 1.0.4
- 1.2.2 — 2026-10-22: Baş sayfa istasyonları (NASA APOD, ISS, hava) üçünci taraflar bilen aloqağa kirmezden evel razılıq başlığı (qabul etilgenge qadar hiç bir şey soralmay); NASA APOD künlik keşte saqlana; DEMO_KEY ipucı ancaq DEMO_KEY qullanılğanda; yerli alert() sayfa içi bildirim ile deñiştirildi; metin ≥ 12 px, büyük maqsadlar ve 360 px'te ufqiy taşma yoq.

- 1.0.4 — 2026-10-12: versiya ve soñki yañılama tarihi ilâvede kösterile

### 2026 senesi oktâbrniñ 11'i (üçünci keçiş) — versiya 1.0.3
- 3 istasyonnıñ avtomatik yüklenmesi brauzer "oflayn" bildirgende endi başlamay (kerek olmağan qırmızı hatalar yoq); keçiktirilgen soramlar bağlantı tiklengende çalışa. Basma stili (ancaq istasyonlar, idare unsurları yoq). CSP: haş tekrar esaplandı.

### 2026 senesi oktâbrniñ 11'i (ekinci keçiş) — versiya 1.0.2
- İnternetsiz çalışqan 5 yardımcı alet (parol yaratıcı, UUID v4, haş, Unix vaqtı, Base64) ile yañı "Yerli · şebekesiz" kategoriyası; oflayn çubuq; soñki saqlanğan netice şebeke hataları astında körüne (ihtiyariy, silinebile); 16 kategoriyada 52 widget; CSP: haş tekrar esaplandı (yañı host yoq).

### 2026 senesi oktâbrniñ 11'i
- Versiya 1.0.1 ("İstasyon aqqında" bölümünde kösterile).
- Erişilebilirlik: "API fără frontiere" başlığı endi `<h1>`, kart başlıqları ise `<h2>` (doğru başlıq tertibi); axe-core 1280 ve 360 px'te 0 bozuv bildire.
- CSP: `script-src`, `'unsafe-inline'` yerine SHA-256 haşı qullana.
- "Menbalar ve atıflar" penceresi API'lerniñ erişilebilirliginiñ/formatınıñ 2026 senesi oktâbrniñ 11'inde tekrar teşkerilemegenini açıq köstere (şebeke erişimi yoq); "Zarar körgen parol mı?" widgeti taqlit cevap bilen tekrar sınaldı (çalışa).

**11.10.2026'da teşkerilgen menbalar:** hiç biri: üçünci taraf API'lerniñ (NumbersAPI, disease.sh, SpaceX-API, ipapi.co ve ilâh.) vaziyeti 11.10.2026'da asıl menbalardan tasdıqlanamadı; cedvel mevcut ihtarnı saqlay.

## Lisenziya

MIT — LICENSE dosyasını kör'ñiz.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, aloqa: alexio@trom.tf

## Hulâsa

API fără frontiere 52 widgetli (bedava umumiy API'ler üzerinden 47 ve oflayn çalışqan 5 yerli alet) (hava, uzay, sanat, kitaplar, valyuta, parol sızıntısı teşkerüvi ve ilâh.) bir dosyalı HTML panelidir; hesapsız ve öz telemetriyasızdır. Bu seriadaki oflayn ilâvelerden farqlı olaraq malümat köstermek içün internetke muhtac. Üç widget (hava, NASA resimi, ISS) Sazlamalarda söndirilmese, açılğanda avtomatik yüklene; er diger widget menbası ile ancaq tuğmesini basqanıñızda aloqağa kire ve er menba IP adresiñizni köre. Malümat ancaq taqlit cevaplarnen sınaldı; üçünci taraf API'lerniñ erişilebilirligi ve şartları teşkerilmedi. Lisenziya: MIT (LICENSE'ge baqıñız).
