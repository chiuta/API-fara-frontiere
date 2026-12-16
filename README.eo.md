# API fără frontiere — ricevstacio · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Lasta ĝisdatigo:** 2026-11-22

**Stato:** stabila (2.0.1). 52 fenestraĵoj (widgets); la disponebleco de la eksteraj API-oj ne estas garantiita kaj ne estis kontrolita ĉe realaj serviloj.

**Senrete:** parte. La fasado, la 5 lokaj iloj kaj la Request lab malfermiĝas senrete post la unua vizito (service worker); la 47 API-kartoj bezonas retan konekton kaj kontaktas sian fonton nur post kiam vi premas la butonon (la 3 ĉefaj stacioj nur post kiam vi konsentas).

Lingvoj de la fasado: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Unusola HTML-dosiero kun 52 fenestraĵoj (47 per publikaj API-oj — vetero, kosmo, arto, libroj, kurzoj, pasvorta kontrolo ktp. — kaj 5 lokaj iloj funkciantaj senrete), sen konto, sen propra telemetrio kaj sen propra servilo.

**Vivanta apo:** https://chiuta.github.io/API-fara-frontiere/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Indeksa paĝo de „stacioj“: ĉiu karto rekte el via retumilo demandas senpagan publikan API-on kaj montras la rezulton. Ne ekzistas peranta servilo prizorgata de la aŭtoro. Male al la senretaj apoj de la sama serio, ĉi tiu **bezonas interreton** por montri datumojn: la dosiero mem ne enhavas la datumojn, nur la fasadon.

La 52 fenestraĵoj estas grupigitaj en 16 kategoriojn: Vetero kaj medio, Kosmo, Bestoj, Arto kaj kulturo, Distro, Muziko, Manĝaĵoj kaj trinkaĵoj, Financo kaj kripto, Landoj kaj geografio, Vortoj kaj scio, Humuro kaj inspiro, Sekureco, Sano, Identeco kaj testdatumoj, Programado kaj iloj, Loka · sen reto.

## Funkcioj

Kontrolitaj en la kodo kaj en aŭtomataj testoj kun imititaj (mocked) respondoj (dum la kontrolo mi ne povis uzi la eksteran reton):

- **Novaĵo en 2.0.0 — Request lab (butono ⚗ en la kapo):** loke konservitaj kolektoj de GET-petoj, medioj kun variabloj `{{name}}`, asertoj pri respondoj (stato, tempo, JSON-vojoj, tipoj, komparoj, enhavas), ĉenitaj ruloj, kie eltiritaj valoroj nutras la sekvan peton, komparo kun la antaŭa rulo, importo/eksporto de JSON kaj cURL (nur GET). Petoj povas iri nur al gastigantoj jam permesitaj de la CSP (neniuj novaj gastigantoj); neniuj kapoj nek korpoj estas sendataj. Importo de OpenAPI ne estas inkluzivita en ĉi tiu versio.
- 52 kartoj (47 enretaj + 5 lokaj), kun serĉo (indiferenta al diakritaj signoj), filtrado laŭ kategorio kaj ŝatataĵoj (★, konservataj loke).
- Ĉiu peto havas tempolimon de 12 s; ĉe malsukceso la karto montras la kaŭzon (reto neatingebla, tempolimo superita, HTTP nnn) kaj butonon „Reprovi“. La peta butono estas malŝaltita dum peto progresas; Enter en la kampoj ekigas la peton.
- Datumoj ricevitaj de la API-oj estas eskapigitaj antaŭ montrado; eksteraj ligiloj estas akceptataj nur se ili estas `http(s)`.
- „Kompromitita pasvorto?“: kalkulas SHA-1 loke kaj sendas al Have I Been Pwned nur la unuajn 5 signojn de la haŝo (k-anonimeco); la pasvorto neniam forlasas la retumilon.
- **Loka · sen reto** (neniuj petoj, funkcias senrete): pasvorta generilo (`crypto.getRandomValues`, senbiasa, taksita entropio), UUID v4, haŝo de teksto (SHA-256/384/512, SHA-1, Web Crypto — postulas sekuran kuntekston), Unix-tempo ↔ dato, Base64 UTF-8; butono „Kopii“.
- **Senrete:** averta strio kiam vi ne havas konekton (kun ŝparvojo al la lokaj kartoj); ĉe reta eraro/tempolimo la karto montras sub la eraro la lastan sukcesan rezulton, konservitan loke kiel tekston (laŭvola, malŝalteblas kaj forigeblas el la Agordoj; ĝi ne estas konservata por „Kompromitita pasvorto?“, „Mia IP-adreso“ kaj la lokaj kartoj).
- Laŭvola NASA-ŝlosilo (Agordoj ⚙), implicite `DEMO_KEY`.
- Malhela/hela temo, Agordoj, „Fontoj kaj atribuoj“.

## Uzgvidilo

1. Malfermu la paĝon. Ĉe la unua vizito nenio estas kontaktata: strio demandas ĉu la 3 ĉefaj stacioj (Vetero nun, NASA Bildo de la tago, ISS) rajtas ŝargiĝi per si mem. Via respondo estas memorata kaj ŝanĝeblas en la Agordoj ⚙; se vi rifuzas, tiuj kartoj ŝargiĝas nur kiam vi premas ilian butonon.
2. Serĉu karton en la supra kampo aŭ elektu kategorion en la filtra strio.
3. Plenigu la kampon de la karto (urbo, nomo, kodo ktp.), se ekzistas, kaj premu **Ricevi** (aŭ Enter).
4. Se aperas „Signalo perdita“, premu **Reprovi** aŭ provu poste: eksteraj fontoj povas esti nedisponeblaj aŭ limigi la nombron de petoj.
5. Marku viajn ŝatatajn kartojn per ★ por ke ili aperu unue en sia kategorio.
6. En la Agordoj ⚙ vi povas konservi vian propran NASA-ŝlosilon (senpaga, el api.nasa.gov) kaj malŝalti aŭtomatan ŝargadon; „Fontoj kaj atribuoj“ listigas la provizantojn.

## Privateco kaj reto

- **Loka konservado (`localStorage`):** `aff_theme` (temo), `aff_favs` (ŝatataĵoj), `aff_nasa_key` (la NASA-ŝlosilo, en klara teksto, se vi konservas ĝin), `aff_auto_hero` (aŭtomata ŝargado), `aff_last` (la lasta rezulto de la kartoj, kiel teksto, maksimume 600 signoj por karto) kaj `aff_keep_last` (la opcio konservi ĝin). Neniuj kuketoj, `sessionStorage` aŭ IndexedDB estas uzataj. Se konservado estas blokita (privata reĝimo), la apo funkcias sen ĝi.
- **Dum malfermo, neniu fonto estas kontaktata ĝis vi konsentas.** Konsenta strio demandas ĉu la 3 ĉefaj stacioj rajtas ekfunkcii per si mem; nur post „Jes, aŭtomate“ (aŭ se vi konservis tiun elekton en la Agordoj) ĉi tiuj fontoj estas kontaktataj ĉe ĉiu malfermo: `geocoding-api.open-meteo.com` kaj `api.open-meteo.com` (la urbo en la karto „Vetero nun“, implicite Bukareŝto), `api.nasa.gov` (via ŝlosilo aŭ `DEMO_KEY`; plus la bildo el `apod.nasa.gov`) kaj `api.wheretheiss.at`. Antaŭ ol vi respondas, kaj post „Ne“, neniu peto estas sendata dum malfermo (testite en `tests/consent.test.mjs`, reto blokita).
- **Ĉiuj aliaj kartoj kontaktas sian fonton nur post kiam vi premas la butonon** en la karto. Tio, kion vi tajpas (urbo, nomo, TVA-numero, VIN, strekkodo, teksto por la QR-kodo ktp.), estas sendata al tiu fonto; teksto por la QR-kodo iras al `api.qrserver.com`.
- Ĉiu kontaktata fonto vidas vian IP-adreson. Petoj estas senditaj sen kuketoj kaj sen Referer-kapo.
- La paĝo havas `Content-Security-Policy` (meta); la propra skripto de la apo estas permesita per SHA-256-haŝo (neniu `'unsafe-inline'` en `script-src`), kaj `connect-src` estas listo de domajnoj: `connect-src` enhavas ĝuste la gastigantojn alvokatajn de la kodo (kontrolite per inventaro). La bilda listo (`img-src`) ankaŭ inkluzivas gastigantojn kie bildoj estas indikitaj de la API-respondoj (ekz. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); tion oni ne povis konfirmi sen reta aliro.
- API-gastigantoj: open-meteo (3 subdomajnoj), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Permesoj de la retumilo: neniuj.

## Limoj kaj avertoj

- La apo ne kontrolas la API-ojn: ili povas fali, ŝanĝi sian formaton, limigi la nombron de petoj aŭ liveri malnovajn datumojn. El la testmedio mi ne povis kontroli la disponeblecon, CORS, ŝlosilojn aŭ aktualajn limojn de iu el ili; la kondiĉojn de ĉiu provizanto oni konsultu rekte ĉe la fonto. Konataj kiel fragilaj/nekontrolitaj: Open Notify (nur HTTP, nesekura), SpaceX-API (komunumaj datumoj, eble malnovaj), NumbersAPI, disease.sh (arkivo), CoinGecko kaj ipapi.co (limoj por aliro sen ŝlosilo), TheMealDB/TheCocktailDB (publika testŝlosilo).
- La datumoj en la fenestraĵoj estas informaj. **Medikamenta etikedo (FDA):** teksto en la angla, nur por usonaj produktoj; ĝi ne estas medicina konsilo kaj ne anstataŭas la kuraciston aŭ apotekiston. **Kurzo, kriptovalutoj, TVA:** ne financa konsilo nek oficiala konfirmo. **Prognozo laŭ persona nomo:** statistika takso, ofte malĝusta; ne uzu ĝin por decidoj pri homoj.
- Bildoj de NASA, muzeoj, TVmaze ktp. povas esti subjektaj al kopirajto aŭ al propraj licencoj; la NASA-karto montras la kredition kiam ĝi estas donita. Vidu „Fontoj kaj atribuoj“ en la apo.
- La fenestraĵo „Fakto pri Chuck Norris“ montras absurdajn ŝercojn prenitajn de ekstera API (la kategorio „explicit“ estas evitata, filtrado ne estas garantiita).
- Kontrolite per imititaj respondoj kaj kun blokita reto, ne per la realaj serviloj. Ĉi tiu versio ne estis testita kontraŭ iu reala API-servilo kaj faras neniun aserton pri ilia disponebleco.

## Loka / senreta ruligo

Elŝutu `index.html` kaj malfermu ĝin en retumilo. La fasado ekfunkcias sen interreto, sed la kartoj montras datumojn nur kun interreta konekto.

## Historio / ŝanĝoprotokolo

- 2.0.1 — 2026-10-27: dokumentaro akordigita kun la kodo (konsento antaŭ ol la 3 ĉefaj stacioj ŝargiĝas, jam realigita), nova `tests/consent.test.mjs`, linioj Stato / Senrete. Detaloj en CHANGELOG.md.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grando

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking

### 1.2.1 — 2026-10-22
- La paĝa titolo (document.title) nun sekvas la lingvon de la fasado anstataŭ konservi la rumanan sufikson.

### 1.1.0 — 2026-10-14
- Savkopio kaj etikedado de datumoj (fff-kit).

### 12 oktobro 2026 — versio 1.0.4
- 1.2.2 — 2026-10-22: Konsenta strio antaŭ ol la stacioj de la ĉefpaĝo (NASA APOD, ISS, vetero) kontaktas triajn partiojn (ĝis akcepto, nenio estas petata); NASA APOD kaŝmemorata tage; la sugesto pri DEMO_KEY nur kiam DEMO_KEY estas uzata; denaska alert() anstataŭigita per sciigo en la paĝo; teksto ≥ 12 px, pli grandaj celoj kaj neniu horizontala superfluo ĉe 360 px.

- 1.0.4 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la apo

### 11 oktobro 2026 (tria trairo) — versio 1.0.3
- La aŭtomata ŝargado de la 3 stacioj ne plu ekas dum la retumilo raportas „senreta“ (neniuj senbezonaj ruĝaj eraroj); prokrastitaj petoj ruliĝas post rekonekto. Presstilo (nur la stacioj, sen kontroliloj). CSP: haŝo rekalkulita.

### 11 oktobro 2026 (dua trairo) — versio 1.0.2
- Nova kategorio „Loka · sen reto“ kun 5 iloj funkciantaj sen interreto (pasvorta generilo, UUID v4, haŝo, Unix-tempo, Base64); senreta strio; la lasta konservita rezulto aperas sub retaj eraroj (laŭvola, forigebla); 52 fenestraĵoj en 16 kategorioj; CSP: haŝo rekalkulita (neniuj novaj gastigantoj).

### 11 oktobro 2026
- Versio 1.0.1 (montrata en „Pri la stacio“).
- Alirebleco: la titolo „API fără frontiere“ nun estas `<h1>`, kaj la kartaj titoloj estas `<h2>` (ĝusta ordo de titoloj); axe-core raportas 0 malobservojn ĉe 1280 kaj 360 px.
- CSP: `script-src` uzas SHA-256-haŝon anstataŭ `'unsafe-inline'`.
- La fenestro „Fontoj kaj atribuoj“ eksplicite notas ke la disponeblo/formato de la API-oj ne povis esti denove kontrolita la 11-an de oktobro 2026 (neniu reta aliro); la fenestraĵo „Kompromitita pasvorto?“ estis retestita per imitita respondo (ĝi funkcias).

**Fontoj kontrolitaj la 11.10.2026:** neniuj: la stato de eksteraj API-oj (NumbersAPI, disease.sh, SpaceX-API, ipapi.co ktp.) ne povis esti konfirmita el primaraj fontoj la 11.10.2026; la listo konservas la ekzistantan averton.

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

API fără frontiere estas unudosiera HTML-panelo kun 52 fenestraĵoj (47 per senpagaj publikaj API-oj plus 5 lokaj iloj funkciantaj senrete) (vetero, kosmo, arto, libroj, valutoj, kontrolo de pasvorta liko ktp.), sen konto kaj sen propra telemetrio. Male al la senretaj apoj de ĉi tiu serio, ĝi bezonas interreton por montri datumojn. Tri fenestraĵoj (vetero, NASA-bildo, ISS) ŝargiĝas aŭtomate dum malfermo krom se malŝaltitaj en la Agordoj; ĉiu alia fenestraĵo kontaktas sian fonton nur kiam vi premas ĝian butonon, kaj ĉiu fonto vidas vian IP-adreson. La datumoj estis testitaj nur per imititaj respondoj; la disponebleco kaj kondiĉoj de eksteraj API-oj ne estas kontrolitaj. Licenco: MIT (vidu LICENSE).
