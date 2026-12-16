# API fără frontiere — stacion marrës · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Gjendja:** e qëndrueshme (2.0.1). 52 widget-e; disponueshmëria e API-ve të palëve të treta nuk është e garantuar dhe nuk është kontrolluar në serverë realë.

**Offline:** pjesërisht. Ndërfaqja, 5 mjetet lokale dhe Request lab hapen offline pas vizitës së parë (service worker); 47 kartat API kanë nevojë për lidhje me rrjetin dhe kontaktojnë burimin e tyre vetëm pasi të shtypni butonin (3 stacionet kryesore vetëm pasi të pranoni).

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një skedar i vetëm HTML me 52 widget-e (47 mbi API publike — moti, hapësira, arti, librat, kurset e këmbimit, kontrolli i fjalëkalimeve etj. — dhe 5 mjete lokale që punojnë offline), pa llogari, pa telemetri të vetin dhe pa server të vetin.

**Aplikacioni drejtpërdrejt:** https://chiuta.github.io/API-fara-frontiere/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Një faqe indeksi me „stacione": çdo kartë i drejton një pyetje drejtpërdrejt nga shfletuesi juaj një API publike falas dhe shfaq rezultatin. Nuk ka asnjë server ndërmjetës të drejtuar nga autori. Ndryshe nga aplikacionet offline të së njëjtës seri, ky **ka nevojë për internet** për të shfaqur të dhëna: vetë skedari nuk i përmban të dhënat, vetëm ndërfaqen.

52 widget-et janë të grupuara në 16 kategori: Moti dhe mjedisi, Hapësira, Kafshët, Arti dhe kultura, Argëtimi, Muzika, Ushqimi dhe pijet, Financa dhe kripto, Vendet dhe gjeografia, Fjalët dhe dija, Humori dhe frymëzimi, Siguria, Shëndeti, Identiteti dhe të dhëna testimi, Zhvillimi dhe mjete, Lokale · pa rrjet.

## Veçoritë

Të verifikuara në kod dhe në teste të automatizuara me përgjigje të simuluara (gjatë verifikimit nuk munda të përdorja rrjetin e jashtëm):

- **E re në 2.0.0 — Request lab (butoni ⚗ në krye):** koleksione kërkesash GET të ruajtura lokalisht, mjedise me ndryshore `{{name}}`, pohime mbi përgjigjet (statusi, koha, shtigjet JSON, llojet, krahasimet, përmban), ekzekutime të zinxhiruara ku vlerat e nxjerra ushqejnë kërkesën e radhës, krahasim me ekzekutimin e mëparshëm, import/eksport JSON dhe cURL (vetëm GET). Kërkesat mund të shkojnë vetëm te hostet e lejuara tashmë nga CSP (pa hoste të reja); nuk dërgohen kokë (headers) as trupa. Importi i OpenAPI nuk përfshihet në këtë version.
- 52 karta (47 online + 5 lokale), me kërkim (pa dallim shenjash diakritike), filtrim sipas kategorisë dhe të preferuara (★, të ruajtura lokalisht).
- Çdo kërkesë ka afat 12 s; në rast dështimi karta shfaq shkakun (rrjeti nuk disponohet, skadoi koha, HTTP nnn) dhe një buton „Provo përsëri". Butoni i kërkesës çaktivizohet gjatë kërkesës; Enter në fusha e nis kërkesën.
- Të dhënat e marra nga API-të escape-ohen para shfaqjes; lidhjet e jashtme pranohen vetëm nëse janë `http(s)`.
- „Fjalëkalim i komprometuar?": llogarit SHA-1 lokalisht dhe dërgon te Have I Been Pwned vetëm 5 shenjat e para të hash-it (k-anonimitet); fjalëkalimi nuk largohet kurrë nga shfletuesi.
- **Lokale · pa rrjet** (pa kërkesa, punojnë offline): gjenerator fjalëkalimesh (`crypto.getRandomValues`, pa anim, entropi e vlerësuar), UUID v4, hash teksti (SHA-256/384/512, SHA-1, Web Crypto — kërkon kontekst të sigurt), koha Unix ↔ data, Base64 UTF-8; butoni „Kopjo".
- **Offline:** një shirit paralajmërimi kur nuk keni lidhje (me një shkurtore te kartat lokale); në rast gabimi rrjeti/skadimi të kohës, karta shfaq nën gabim rezultatin e fundit të suksesshëm, të ruajtur lokalisht si tekst (opsionale, mund të çaktivizohet dhe fshihet nga Cilësimet; nuk ruhet për „Fjalëkalim i komprometuar?", „Adresa ime IP" dhe kartat lokale).
- Çelës NASA opsional (Cilësimet ⚙), `DEMO_KEY` si parazgjedhje.
- Temë e errët/e çelët, Cilësimet, „Burimet dhe atribuimet".

## Udhëzues përdorimi

1. Hapni faqen. Në vizitën e parë nuk kontaktohet asgjë: një shirit pyet nëse 3 stacionet kryesore (Moti tani, Fotoja e ditës e NASA-s, ISS) mund të ngarkohen vetë. Përgjigjja juaj mbahet mend dhe mund të ndryshohet te Cilësimet ⚙; nëse refuzoni, ato karta ngarkohen vetëm kur shtypni butonin e tyre.
2. Kërkoni një kartë në fushën e sipërme ose zgjidhni një kategori nga shiriti i filtrit.
3. Plotësoni fushën e kartës (qytet, emër, kod etj.), nëse ka, dhe shtypni **Receive** (ose Enter).
4. Nëse shfaqet „Signal lost", shtypni **Retry** ose provoni më vonë: burimet e palëve të treta mund të mos disponohen ose mund të kufizojnë kërkesat.
5. Shënoni kartat tuaja të preferuara me ★ që të shfaqen të parat në kategorinë e tyre.
6. Te Cilësimet ⚙ mund të ruani çelësin tuaj NASA (falas, nga api.nasa.gov) dhe të çaktivizoni ngarkimin automatik; „Burimet dhe atribuimet" rendit ofruesit.

## Privatësia dhe rrjeti

- **Ruajtja lokale (`localStorage`):** `aff_theme` (tema), `aff_favs` (të preferuarat), `aff_nasa_key` (çelësi NASA, në tekst të qartë, nëse e ruani), `aff_auto_hero` (ngarkimi automatik), `aff_last` (rezultati i fundit i kartave, si tekst, maks. 600 shenja për kartë) dhe `aff_keep_last` (opsioni për ta ruajtur). Nuk përdoren cookies, `sessionStorage` apo IndexedDB. Nëse ruajtja është e bllokuar (mënyra private), aplikacioni punon pa të.
- **Gjatë hapjes, asnjë burim nuk kontaktohet derisa të pranoni.** Një shirit pëlqimi pyet nëse 3 stacionet kryesore mund të nisin vetë; vetëm pas „Yes, automatically" (ose nëse e keni ruajtur këtë zgjedhje te Cilësimet) këto burime kontaktohen në çdo hapje: `geocoding-api.open-meteo.com` dhe `api.open-meteo.com` (qyteti në kartën „Moti tani", Bukureshti si parazgjedhje), `api.nasa.gov` (çelësi juaj ose `DEMO_KEY`; plus imazhi nga `apod.nasa.gov`) dhe `api.wheretheiss.at`. Para se të përgjigjeni, dhe pas „No", nuk dërgohet asnjë kërkesë gjatë hapjes (testuar në `tests/consent.test.mjs`, rrjeti i bllokuar).
- **Të gjitha kartat e tjera e kontaktojnë burimin e tyre vetëm pasi të shtypni butonin** në kartë. Ajo që shkruani (qytet, emër, numër TVSH, VIN, barkod, tekst për kodin QR etj.) i dërgohet atij burimi; teksti për kodin QR shkon te `api.qrserver.com`.
- Çdo burim i kontaktuar e sheh adresën tuaj IP. Kërkesat dërgohen pa cookies dhe pa kokën Referer.
- Faqja ka një `Content-Security-Policy` (meta); skripti i vetë aplikacionit lejohet me një hash SHA-256 (pa `'unsafe-inline'` në `script-src`), dhe `connect-src` është një listë domenesh: `connect-src` përmban saktësisht hostet që thërret kodi (verifikuar me inventar). Lista e imazheve (`img-src`) përfshin edhe hoste ku imazhet tregohen nga përgjigjet e API-ve (p.sh. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); këto nuk mund të konfirmoheshin pa qasje në rrjet.
- Hostet e API-ve: open-meteo (3 nëndomene), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Lejet e shfletuesit: asnjë.

## Kufizime dhe paralajmërime

- Aplikacioni nuk ka kontroll mbi API-të: ato mund të bien, të ndryshojnë formatin, të kufizojnë kërkesat ose të kthejnë të dhëna të vjetruara. Nga mjedisi i testimit nuk munda të verifikoj disponueshmërinë, CORS-in, çelësat apo kufijtë aktualë të asnjërit prej tyre; kushtet e çdo ofruesi duhen konsultuar drejtpërdrejt te burimi. Të njohura si të brishta/të paverifikuara: Open Notify (vetëm HTTP, i pasigurt), SpaceX-API (të dhëna të komunitetit, ndoshta të vjetruara), NumbersAPI, disease.sh (arkiv), CoinGecko dhe ipapi.co (kufij për qasje pa çelës), TheMealDB/TheCocktailDB (çelës publik testimi).
- Të dhënat në widget-e janë informuese. **Fleta e ilaçit (FDA):** tekst në anglisht, vetëm për produkte amerikane; nuk është këshillë mjekësore dhe nuk zëvendëson mjekun apo farmacistin. **Kursi i këmbimit, kriptovalutat, TVSH:** nuk janë këshillë financiare apo konfirmim zyrtar. **Parashikim nga emri:** një vlerësim statistikor, shpesh i gabuar; mos e përdorni për vendime që prekin njerëz.
- Imazhet nga NASA, muzetë, TVmaze etj. mund t'i nënshtrohen të drejtës së autorit ose licencave të tyre; karta e NASA-s shfaq kreditin kur jepet. Shihni „Burimet dhe atribuimet" në aplikacion.
- Widget-i „Chuck Norris Fact" shfaq shaka absurde të marra nga një API e palës së tretë (kategoria „explicit" shmanget, filtrimi nuk garantohet).
- Verifikuar me përgjigje të simuluara dhe me rrjetin të bllokuar, jo me serverët realë. Ky version nuk u testua me asnjë server real API dhe nuk pretendon asgjë për disponueshmërinë e tyre.

## Ekzekutimi lokalisht / offline

Shkarkoni `index.html` dhe hapeni në një shfletues. Ndërfaqja niset pa internet, por kartat shfaqin të dhëna vetëm me lidhje interneti.

## Historiku / Changelog

- 2.0.1 — 27.10.2026: dokumentacioni u përputh me kodin (pëlqimi para ngarkimit të 3 stacioneve kryesore, i implementuar tashmë), `tests/consent.test.mjs` i ri, rreshtat Status / Offline. Detajet në CHANGELOG.md.
### 1.2.4 — 22.10.2026
- fff-kit 1.1.4: objektiva prekjeje dhe madhësi minimale teksti

### 1.2.3 — 22.10.2026
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking

### 1.2.1 — 22.10.2026
- Titulli i faqes (document.title) tani ndjek gjuhën e ndërfaqes në vend që të mbajë prapashtesën rumune.

### 1.1.0 — 14.10.2026
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 12 tetor 2026 — versioni 1.0.4
- 1.2.2 — 22.10.2026: Shirit pëlqimi para se stacionet e faqes kryesore (NASA APOD, ISS, moti) të kontaktojnë palë të treta (derisa të pranohet, nuk kërkohet asgjë); NASA APOD ruhet në cache për ditë; sugjerimi për DEMO_KEY vetëm kur përdoret DEMO_KEY; alert() natyror u zëvendësua me njoftim brenda faqes; tekst ≥ 12 px, objektiva më të mëdhenj dhe pa tejmbushje horizontale në 360 px.

- 1.0.4 — 12.10.2026: në aplikacion shfaqen versioni dhe data e përditësimit të fundit

### 11 tetor 2026 (kalimi i tretë) — versioni 1.0.3
- Ngarkimi automatik i 3 stacioneve nuk niset më kur shfletuesi raporton „offline" (pa gabime të kuqe të panevojshme); kërkesat e shtyra ekzekutohen një herë me rilidhjen. Stil printimi (vetëm stacionet, pa kontrolle). CSP: hash-i u rillogarit.

### 11 tetor 2026 (kalimi i dytë) — versioni 1.0.2
- Kategori e re „Lokale · pa rrjet" me 5 mjete që punojnë pa internet (gjenerator fjalëkalimesh, UUID v4, hash, koha Unix, Base64); shirit offline; rezultati i fundit i ruajtur shfaqet nën gabimet e rrjetit (opsional, i fshirshëm); 52 widget-e në 16 kategori; CSP: hash-i u rillogarit (pa hoste të reja).

### 11 tetor 2026
- Versioni 1.0.1 (shfaqet te „Rreth stacionit").
- Aksesueshmëria: titulli „API fără frontiere" tani është `<h1>`, dhe titujt e kartave janë `<h2>` (renditje e saktë e titujve); axe-core raporton 0 shkelje në 1280 dhe 360 px.
- CSP: `script-src` përdor një hash SHA-256 në vend të `'unsafe-inline'`.
- Dritarja „Burimet dhe atribuimet" thekson shprehimisht se disponueshmëria/formati i API-ve nuk mund të riverifikohej më 11 tetor 2026 (pa qasje në rrjet); widget-i „Fjalëkalim i komprometuar?" u ritestua me përgjigje të simuluar (punon).

**Burimet e verifikuara më 11.10.2026:** asnjë: gjendja e API-ve të palëve të treta (NumbersAPI, disease.sh, SpaceX-API, ipapi.co etj.) nuk mund të konfirmohej nga burime parësore më 11.10.2026; lista e mban paralajmërimin ekzistues.

## Licenca

MIT — shihni skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

API fără frontiere është një panel HTML me një skedar të vetëm me 52 widget-e (47 mbi API publike falas plus 5 mjete lokale që punojnë offline) (moti, hapësira, arti, librat, monedha, kontrolli i rrjedhjes së fjalëkalimit etj.), pa llogari dhe pa telemetri të vetin. Ndryshe nga aplikacionet offline të kësaj serie, ka nevojë për internet për të shfaqur të dhëna. Tre widget-e (moti, imazhi i NASA-s, ISS) ngarkohen automatikisht kur hapet, përveç nëse çaktivizohen te Cilësimet; çdo widget tjetër kontakton burimin e vet vetëm kur shtypni butonin e tij, dhe çdo burim e sheh adresën tuaj IP. Të dhënat u testuan vetëm me përgjigje të simuluara; disponueshmëria dhe kushtet e API-ve të palëve të treta nuk janë verifikuar. Licenca: MIT (shihni LICENSE).
