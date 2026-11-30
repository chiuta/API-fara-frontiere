# API fără frontiere — statio recipiendi · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.1.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis (2.0.1). 52 instrumenta (widgets); praesto esse API aliena non praestatur neque in veris servis exploratum est.

**Sine rete:** ex parte. Interfacies, 5 instrumenta localia et Request lab post primam visitationem sine rete aperiuntur (service worker); 47 tesserae API nexum retis requirunt et fontem suum tantum contingunt postquam nutum premis (3 stationes principales tantum postquam consentis).

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Unum fasciculum HTML cum 52 instrumentis (47 per API publicas — tempestas, spatium, ars, libri, pretia mutationis, probatio tesserae secretae, et cetera — et 5 utilia localia sine rete operantia), sine ratione, sine telemetria propria, sine servo proprio.

**Applicatio viva:** https://chiuta.github.io/API-fara-frontiere/

![Imago tabulae](screenshot.en.png)

## Quid sit

Pagina indicis „stationum“: quaeque tessera rogat directe ex navigatro tuo API publicam gratuitam et eventum ostendit. Nullus est servus intermedius ab auctore administratus. Aliter atque applicationes sine rete eiusdem seriei, haec **interrete eget** ad data ostendenda: fasciculus ipse data non continet, sed interfaciem tantum.

52 instrumenta in 16 genera distributa sunt: Tempestas et ambitus, Spatium, Animalia, Ars et cultura, Oblectamentum, Musica, Cibus et potus, Pecunia et crypto, Terrae et geographia, Verba et scientia, Facetiae et inspiratio, Securitas, Valetudo, Identitas et data probationis, Evolutio et utilia, Locale · sine rete.

## Facultates

In codice et in probationibus automatis cum responsis simulatis (mocked) comprobatae (inter comprobationem rete externo uti non potui):

- **Novum in 2.0.0 — Request lab (bottonus ⚗ in capite):** collectiones rogationum GET localiter servatae, ambitus cum variabilibus `{{name}}`, adsertiones de responsis (status, tempus, viae JSON, genera, comparationes, continet), cursus catenati in quibus valores extracti proximam rogationem alunt, comparatio cum cursu priore, importatio/exportatio JSON et cURL (GET tantum). Rogationes ad hospites tantum iam a CSP permissos ire possunt (nulli hospites novi); nulla capita nec corpora mittuntur. Importatio OpenAPI in hac versione non inest.
- 52 tesserae (47 in rete + 5 locales), cum quaestione (diacriticorum neglegente), filtratione per genus et favoritis (★, localiter servatis).
- Quaeque rogatio terminum 12 s habet; si deficit, tessera causam ostendit (rete non praesto, tempus exactum, HTTP nnn) et bottonum „Iterum tenta“. Bottonus rogationis inhabilitatur dum rogatio fit; Enter in campis rogationem excitat.
- Data ab API accepta ante ostensionem eliduntur (escape); nexus externi tantum si `http(s)` sunt accipiuntur.
- „Tessera secreta compromissa?“: SHA-1 localiter computat et ad Have I Been Pwned primos tantum 5 characteres hash mittit (k-anonymitas); tessera secreta numquam navigrum relinquit.
- **Locale · sine rete** (nullae rogationes, sine rete operantur): generator tesserarum secretarum (`crypto.getRandomValues`, sine inclinatione, entropia aestimata), UUID v4, hash textus (SHA-256/384/512, SHA-1, Web Crypto — contextum securum requirit), tempus Unix ↔ dies, Base64 UTF-8; bottonus „Exscribe“.
- **Sine rete:** vitta monitoria cum nexum non habes (cum compendio ad tesseras locales); in errore retis/tempore exacto tessera sub errore ultimum eventum prosperum ostendit, localiter ut textum servatum (optionale, in Configurationibus inhabilitari et deleri potest; non servatur pro „Tessera secreta compromissa?“, „Mea inscriptio IP“ et tesseris localibus).
- Clavis NASA optionalis (Configurationes ⚙), per defaltam `DEMO_KEY`.
- Thema obscurum/clarum, Configurationes, „Fontes et adtributiones“.

## Manuale usoris

1. Paginam aperi. In prima visitatione nihil contingitur: vitta quaerit num 3 stationes principales (Tempestas nunc, NASA Imago diei, ISS) sponte onerari possint. Responsum tuum memoriae mandatur et in Configurationibus ⚙ mutari potest; si recusas, illae tesserae tantum onerantur cum bottonum earum premis.
2. Tesseram quaere in campo superiore aut genus ex vitta filtrorum elige.
3. Campum tesserae imple (urbs, nomen, codex, et cetera), si adest, et preme **Recipe** (aut Enter).
4. Si „Signum amissum“ apparet, preme **Iterum tenta** aut postea conare: fontes alieni praesto non esse possunt aut numerum rogationum limitare.
5. Tesseras dilectas nota per ★ ut primae in suo genere appareant.
6. In Configurationibus ⚙ clavem tuam NASA (gratuitam, ex api.nasa.gov) servare et oneratum automaticum exstinguere potes; „Fontes et adtributiones“ praebitores enumerat.

## Secretum et rete

- **Repositorium locale (`localStorage`):** `aff_theme` (thema), `aff_favs` (favorita), `aff_nasa_key` (clavis NASA, textu aperto, si eam servas), `aff_auto_hero` (oneratum automaticum), `aff_last` (ultimus eventus tesserarum, ut textus, max. 600 characteres per tesseram) et `aff_keep_last` (optio eum servandi). Nulla crustula, `sessionStorage` aut IndexedDB adhibentur. Si repositorium impeditur (modus privatus), applicatio sine eo operatur.
- **In apertione nullus fons contingitur donec consentis.** Vitta consensus quaerit num 3 stationes principales sponte incipere possint; tantum post „Ita, automatice“ (aut si illam electionem in Configurationibus servasti) hi fontes in qualibet apertione contingentur: `geocoding-api.open-meteo.com` et `api.open-meteo.com` (urbs in tessera „Tempestas nunc“, per defaltam Bucarestum), `api.nasa.gov` (clavis tua aut `DEMO_KEY`; praeterea imago ex `apod.nasa.gov`) et `api.wheretheiss.at`. Antequam respondes, et post „Non“, nulla rogatio in apertione mittitur (probatum in `tests/consent.test.mjs`, rete impedito).
- **Omnes aliae tesserae fontem suum tantum contingunt postquam bottonum in tessera premis.** Quod scribis (urbs, nomen, numerus TVA, VIN, codex lineatus, textus pro codice QR, et cetera) ad illum fontem mittitur; textus pro codice QR ad `api.qrserver.com` it.
- Quisque fons contactus inscriptionem tuam IP videt. Rogationes sine crustulis et sine capite Referer mittuntur.
- Pagina `Content-Security-Policy` (meta) habet; scriptum proprium applicationis per hash SHA-256 permittitur (nullum `'unsafe-inline'` in `script-src`), et `connect-src` index dominiorum est: `connect-src` exacte hospites a codice vocatos continet (inventario comprobatum). Index imaginum (`img-src`) etiam hospites includit ubi imagines a responsis API indicantur (e.g. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); haec sine aditu ad rete confirmari non potuerunt.
- Hospites API: open-meteo (3 subdomain), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Permissiones navigatri: nullae.

## Fines et monita

- Applicatio API non regit: cadere, formam mutare, numerum rogationum limitare aut data obsoleta reddere possunt. Ex ambitu probationis neque praesto esse neque CORS neque claves neque limites hodiernos ullius earum verificare potui; condiciones cuiusque praebitoris directe ad fontem consulendae sunt. Fragiles/non verificatae notae: Open Notify (HTTP tantum, insecura), SpaceX-API (data communitatis, fortasse obsoleta), NumbersAPI, disease.sh (archivum), CoinGecko et ipapi.co (limites aditus sine clave), TheMealDB/TheCocktailDB (clavis probationis publica).
- Data in instrumentis informationis causa sunt. **Titulus medicamenti (FDA):** textus Anglice, pro productis Civitatum Foederatarum tantum; non est consilium medicum nec medicum aut pharmacopolam substituit. **Pretium mutationis, cryptocurrentiae, TVA:** non consilium pecuniarium nec confirmatio officialis. **Praedictio ex praenomine:** aestimatio statistica, saepe falsa; ne ea utaris ad decisiones de hominibus.
- Imagines ex NASA, museis, TVmaze, et cetera iuri auctoris aut licentiis propriis subesse possunt; tessera NASA creditum ostendit cum datur. Vide „Fontes et adtributiones“ in applicatione.
- Instrumentum „Factum de Chuck Norris“ iocos absurdos ex API aliena sumptos ostendit (genus „explicit“ vitatur, filtratio non praestatur).
- Comprobatum cum responsis simulatis et rete impedito, non cum veris servis. Haec versio contra nullum verum servum API probata non est et de eorum praesto esse nihil adfirmat.

## Cursus localis / sine rete

`index.html` deporta et in navigatro aperi. Interfacies sine interrete incipit, sed tesserae data tantum cum nexu interretis ostendunt.

## Historia / acta mutationum

- 2.0.1 — 2026-10-27: documentatio cum codice conciliata (consensus antequam 3 stationes principales onerentur, iam effectus), novum `tests/consent.test.mjs`, lineae Status / Sine rete. Singula in CHANGELOG.md.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: areae tactus et magnitudo textus minima

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking

### 1.2.1 — 2026-10-22
- Titulus paginae (document.title) nunc linguam interfaciei sequitur neque suffixum Romanicum retinet.

### 1.1.0 — 2026-10-14
- Exemplar subsidiarium et notatio datorum (fff-kit).

### 12 Octobris 2026 — versio 1.0.4
- 1.2.2 — 2026-10-22: Vitta consensus antequam stationes paginae primae (NASA APOD, ISS, tempestas) tertias partes contingant (donec acceptatur, nihil rogatur); NASA APOD per diem in cella repositum; admonitio de DEMO_KEY tantum cum DEMO_KEY adhibetur; alert() nativum nuntio in pagina substitutum; textus ≥ 12 px, areae maiores et nulla superfluentia horizontalis ad 360 px.

- 1.0.4 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026 (tertia recensio) — versio 1.0.3
- Oneratum automaticum 3 stationum non iam incipit dum navigrum „sine rete“ nuntiat (nulli errores rubri supervacui); rogationes dilatae cum rursus nexum fit exsequuntur. Stilus impressionis (stationes tantum, sine regulatoribus). CSP: hash recomputatum.

### 11 Octobris 2026 (secunda recensio) — versio 1.0.2
- Novum genus „Locale · sine rete“ cum 5 utilibus sine interrete operantibus (generator tesserarum secretarum, UUID v4, hash, tempus Unix, Base64); vitta sine rete; ultimus eventus servatus sub erroribus retis apparet (optionalis, deleri potest); 52 instrumenta in 16 generibus; CSP: hash recomputatum (nulli hospites novi).

### 11 Octobris 2026
- Versio 1.0.1 (in „De statione“ ostensa).
- Accessibilitas: titulus „API fără frontiere“ nunc est `<h1>`, et tituli tesserarum sunt `<h2>` (ordo titulorum rectus); axe-core 0 violationes ad 1280 et 360 px nuntiat.
- CSP: `script-src` hash SHA-256 adhibet pro `'unsafe-inline'`.
- Fenestra „Fontes et adtributiones“ expresse notat praesto esse/formam API die 11 Octobris 2026 iterum verificari non potuisse (sine aditu ad rete); instrumentum „Tessera secreta compromissa?“ cum responso simulato iterum probatum est (operatur).

**Fontes verificati die 11.10.2026:** nulli: status API alienarum (NumbersAPI, disease.sh, SpaceX-API, ipapi.co, et cetera) ex fontibus primariis die 11.10.2026 confirmari non potuit; index monitum exstans retinet.

## Licentia

MIT — vide fasciculum LICENSE.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium

API fără frontiere tabula est in uno fasciculo HTML cum 52 instrumentis (47 per API publicas gratuitas et 5 utilia localia sine rete operantia) (tempestas, spatium, ars, libri, monetae, probatio violationis tesserae secretae, et cetera), sine ratione et sine telemetria propria. Aliter atque applicationes sine rete huius seriei, interrete eget ad data ostendenda. Tria instrumenta (tempestas, imago NASA, ISS) in apertione sponte onerantur nisi in Configurationibus exstincta; quodvis aliud instrumentum fontem suum tantum contingit cum bottonum eius premis, et quisque fons inscriptionem tuam IP videt. Data cum responsis simulatis tantum probata sunt; praesto esse et condiciones API alienarum non verificata sunt. Licentia: MIT (vide LICENSE).
