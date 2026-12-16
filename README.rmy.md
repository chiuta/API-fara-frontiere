# API fără frontiere — stanția vaś te lel · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.1.3 · **Peski sikavdi nevipen:** 2026-11-22

**Stari:** stabilo (2.0.1). 52 widgeturi; so si le trećone API-ngo, kodoleski na si garancia kaj si-len e puterea te kerel buti, thaj na sas dikhle pe čačune servurja.

**Offline:** ek kotor. O interfaţa, le 5 lokalne instrumenturja thaj o Request lab phundrèn offline pala e properi avriveripen (service worker); le 47 kartički API kamèn rețea thaj phenèn pe peskere sursa numa pala so mukhes e buton (le 3 bare stanții numa pala so ploin).

Limbi le interfaţaki: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jekh HTML file le 52 widgeturenca (47 pe publice API — vremea, kosmosi, arta, lila, kursurja le love, dikhipen le parolako thaj aver — thaj 5 lokale utilitari save kèrèn buti offline), bi contosko, bi telemetria peskri thaj bi servuri peskro.

**Applicația dži-e-vdar:** https://chiuta.github.io/API-fara-frontiere/

![Screenshot](screenshot.en.png)

## So si

Jekh paǵina index le "stanțiengi": sáko kartička phučel jekh bi-love publico API direkt andar o brauzeri tiro thaj sikavel o rezultato. Nas servuri maškar kerdo katar o autori. Aver sar le offline applicații andar kadava serialo, kadava **kamel internet** te sikavel datele: o file korkoro naj les e datele, numa o interfaţa.

Le 52 widgeturi si grupime andar 16 categorii: Vremea thaj Mediu, Kosmosi, Džuvdipen, Art thaj Kultura, Zabava, Muzika, Xabe thaj Pimata, Finanse thaj Crypto, Thema thaj Geografia, Lava thaj Džanipen, Asaibe thaj Inspirația, Siguranța, Sastipen, Identitate thaj Date vaś Test, Dezvoltare thaj Utilitari, Lokal · bi rețea.

## Funcții

Verificime ando kod thaj ande automate teste e mockuime ašunipnença (na šaj uzinjam e avrijali rețea kana verificinam):

- **Neve ando 2.0.0 — Request lab (butonǐ ⚗ ando header):** lokal garude kolekcii le GET zorjalipnengere, medii e variabilenca `{{name}}`, verificipa le ašunipnengere (status, vrama, JSON drumurja, tipurja, kharkhipa, "si ande"), ćhandine ghelipa kaj le anglune leme valorile den-pe ando aver zorjalipen, kharkhipa e anglune ghelipnaça, import/export JSON thaj cURL (numa GET). Le zorjalipa šaj džan numa kaj o hostja save si phirde katar o CSP (naj neve hostja); naj bičhade headerja vaj body. Import OpenAPI naj ande kadaja versia.
- 52 kartički (47 online + 5 lokale), e rodipnaça (bi diakritikurja), filtrul pe categorii thaj pe pasande (★, garude lokal).
- Sáko zorjalipen si les timeout 12 s; te na kerel buti, e kartička sikavel e sebepi (rețea naj, vrama nakhli, HTTP nnn) thaj jekh buton "Probalin kaj-ek data". O buton le zorjalipnaskoro si bandlo dži kana si ande kerdipen o zorjalipen; Enter ande le cămpurja kerel o zorjalipen.
- Le date lime katar le API si escapuime angla te sikavel-pe; le avrijale linkuri si lime numa te si `http(s)`.
- "Compromisime parola?": ginavel lokal SHA-1 thaj bičhavel numa le anglune 5 semne le hashesko ko Have I Been Pwned (k-anonimitate); e parola ni kana mukhel o brauzeri.
- **Lokal · bi rețea** (bi zorjalipnja, keren buti offline): generatori parolengo (`crypto.getRandomValues`, bi bias, entropia ginavdi), UUID v4, hash textosko (SHA-256/384/512, SHA-1, Web Crypto — kamel siguro kontext), Unix vrama ↔ data, Base64 UTF-8; buton "Kopiin".
- **Offline:** jekh rig upozoripaski kana naj tut rețea (e skurto drom ko lokale kartički); kana si zumavipen rețeaki/timeout, e kartička sikavel tele katar e greșala o palutno rezultato bun, garado lokal sar text (opcionalo, šaj te maren les thaj te del-pe le Setarinen; naj garado vaś "Compromisime parola?", "Miri IP adresa" thaj le lokale kartički).
- Opcionalo NASA kheia (Setarinen ⚙), `DEMO_KEY` sar kodo savo si.
- Kalo/parno tema, Setarinen, "Sursi thaj atribuții".

## Ghid le userosko

1. Phunden e paǵina. Ando anglo avriveripen ni jekh si contactime: jekh rig phučel te šaj le 3 bare stanții (Vremea akana, NASA Fotografia e Divesko, ISS) te lel-pe korkore. O jevap si ginavdo thaj šaj te ruldol ande Setarinen ⚙; te na kames, kadala kartički lel-pe numa kana mukhes pesko buton.
2. Rod jekh kartička ando opral cămpo vaj ikal jekh kategoria andar e filtri-rig.
3. Pherde o cămpo e kartičakoro (foro, anav, kodo, thaj aver), te si, thaj mukh **Lel** (vaj Enter).
4. Te nikli "Semnali našli", mukh **Probalin kaj-ek data** vaj zumav pal ekh vrama: le trećone sursi šaj te na keren buti vaj te limitin le zorjalipnen.
5. Maren ★ pe kartički save kamen, te nikl-pe angle ande lengi kategoria.
6. Ande Setarinen ⚙ šaj te garudes tiri NASA kheia (bi-love, katar api.nasa.gov) thaj te phandes o automatico lelipen; "Sursi thaj atribuții" ginavel le provajderen.

## Privatnost thaj rețea

- **Lokalo garipen (`localStorage`):** `aff_theme` (tema), `aff_favs` (pasande), `aff_nasa_key` (e NASA kheia, ande čačo text, te garuves la), `aff_auto_hero` (automatico lelipen), `aff_last` (o palutno rezultato le kartičengo, sar text, max. 600 semne vaś sáko kartička) thaj `aff_keep_last` (e opcia te garudol). Naj cookie-urja, `sessionStorage` vaj IndexedDB. Te si phandado o garipen (privato mod), e applicația kerel buti bi leste.
- **Kana phundrol, ni jekh sursa na si contactime dži kana na ploin.** Jekh rig e ploimaski phučel te šaj le 3 bare stanții te lel-pe korkore; numa pala "Va, automatico" (vaj te garudan kadava alegipen ande Setarinen) kadala sursi si contactime sáko data kana phundrol: `geocoding-api.open-meteo.com` thaj `api.open-meteo.com` (o foro ando kartička "Vremea akana", Bucureşti sar kodo savo si), `api.nasa.gov` (ti kheia vaj `DEMO_KEY`; thaj e fotografia katar `apod.nasa.gov`) thaj `api.wheretheiss.at`. Angla te del jevap, thaj pala "Na", ni jekh zorjalipen na si bičhado kana phundrol (testime ande `tests/consent.test.mjs`, rețea phandli).
- **Sa le avre kartički contactin pe peskri sursa numa pala so mukhes o buton** ande kartička. So ramos (foro, anav, numero TVA, VIN, barcode, text vaś QR kodo thaj aver) si bičhado kodole sursake; o text vaś QR kodo džal ko `api.qrserver.com`.
- Sáko sursa contactime dikhel ti IP adresa. Le zorjalipa si bičhade bi cookie-urja thaj bi Referer header.
- E paǵina si la `Content-Security-Policy` (meta); o script peskoro e applicațiako si ploime prin hash SHA-256 (naj `'unsafe-inline'` ando `script-src`), thaj `connect-src` si lista domeniengi: `connect-src` si les čačes le hostja save akharel o kod (verificime prin inventar). E lista le fotografiengi (`img-src`) si ande lis ek le hostja kaj le fotografie si phende katar le jevapa le API (sar `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); kadala na šaj sas te phandes bi rețea.
- Hostja API: open-meteo (3 subdomenii), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Permisii le brauzerosko: ni jekh.

## Limite thaj upozoripa

- E applicația naj la kontrola pe le API: šaj te perel-pe, te ruldol o format, te limitin le zorjalipnen vaj te den purane date. Na šaj sas te verificinav katar o test mediu e puterea, CORS, kheia vaj akanutne limite ni jekhe lendar; le termenja sáko provajderoskere si te dikhen direkt ko sursa. Džanle sar nasvale/neverificime: Open Notify (numa HTTP, na siguro), SpaceX-API (date le komunitetosko, šaj te si purane), NumbersAPI, disease.sh (arhiva), CoinGecko thaj ipapi.co (limite vaś o drom bi kheia), TheMealDB/TheCocktailDB (publico test kheia).
- Le date ande widgeturi si informative. **Etiketa le lekarijakiri (FDA):** text ando englezo, numa vaś produkturja katar SUA; na si sfat medicinalo thaj na del-pe ando than le doktorosko vaj le farmacistosko. **Kursi le love, kriptovalute, TVA:** na si sfat financiaro vaj oficialo konfirmipen. **Prezicipen katar o anav:** statistiko ginavipen, but drom nalačho; ma ghin les vaś hotărîri pale manuša.
- Le fotografie katar NASA, muzeje, TVmaze thaj aver šaj te si pe autorsko drepti vaj pe lengre licence; e NASA kartička sikavel o kredit kana si dino. Dikh "Sursi thaj atribuții" ando applicația.
- O widget "Fakto Chuck Norris" sikavel absurde asaipa katar jekh trećo API (e kategoria "explicit" si eskivime, filtrul naj garantime).
- Verificime le mock jevapenca thaj e rețea phandli, na le čačune servurenca. Kadaja versia na sas testime pe ni jekh čačo API servuri thaj na phenel ništo pal lengi puterea.

## Te kerel buti lokal / offline

Ikal tele `index.html` thaj phund les ande brauzeri. O interfaţa lel-pe bi internet, ali le kartički sikaven date numa le internetosko zuralipen.

## Istoria / Changelog

- 2.0.1 — 2026-10-27: dokumentacia kharkhi le kodoça (ploin angla te lel-pe le 3 bare stanții, kerdi dej), neve `tests/consent.test.mjs`, rindi Stari / Offline. Detalii ando CHANGELOG.md.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: touch targets thaj minimum text mărime

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iterații, aparari anti-clickjacking

### 1.2.1 — 2026-10-22
- O titlu le paǵinako (document.title) akana džal pala e limba le interfaţaki, na mukhel o romanikano sufiksi.

### 1.1.0 — 2026-10-14
- Backup thaj markuipen le datengo (fff-kit).

### 12 oktombri 2026 — versia 1.0.4
- 1.2.2 — 2026-10-22: Banner le ploimasko angla te contactin le stanții katar e angluni paǵina (NASA APOD, ISS, vremea) le trećone (dži kana na ploin, ništo na si lelo); NASA APOD si keșuime sáko džes; o hint DEMO_KEY numa kana si phirdi DEMO_KEY; o nativo alert() si ruldo e notica ande paǵina; text ≥ 12 px, mai bare targets thaj naj orizontalo overflow ko 360 px.

- 1.0.4 — 2026-10-12: e versia thaj e data le palutne avrivipnaski si sikade ande applicația

### 11 oktombri 2026 (o trito nakhipen) — versia 1.0.3
- O automatico lelipen le 3 stanțiengo na ankalel-pe kana o brauzeri phenel "offline" (bi zurale lolé greșale); le zorjalipa phandade keren-pe kana avel palpale e rețea. Stil vaś print (numa le stanții, bi kontroluri). CSP: o hash ginavdo palpale.

### 11 oktombri 2026 (o dujto nakhipen) — versia 1.0.2
- Nevi kategoria "Lokal · bi rețea" le 5 utilitarenca save keren buti bi internet (generatori parolengo, UUID v4, hash, Unix vrama, Base64); offline rig; o palutno garado rezultato nikl-pe tele katar le greșale le rețeakere (opcionalo, šaj te mekhel-pe); 52 widgeturi ande 16 categorii; CSP: o hash ginavdo palpale (naj neve hostja).

### 11 oktombri 2026
- Versia 1.0.1 (sikadi ando "Pal e stanția").
- Accesibilitate: o titlu "API fără frontiere" si akana `<h1>`, thaj le titluri le kartičengere si `<h2>` (čači rinďi le titlurengi); axe-core phenel 0 violații ko 1280 thaj 360 px.
- CSP: `script-src` rodel hash SHA-256 ando than le `'unsafe-inline'`.
- O prozoro "Sursi thaj atribuții" phenel sikado kaj e puterea/formatul le API na šaj sas te verificinen palpale ko 11 oktombri 2026 (naj rețea); o widget "Compromisime parola?" si testime palpale le mock jevapenca (kerel buti).

**Sursi verificime ko 11.10.2026:** ni jekh: o stari le trećone API-ngo (NumbersAPI, disease.sh, SpaceX-API, ipapi.co thaj aver) na šaj sas te konfirmil-pe katar le angluni sursi ko 11.10.2026; e lista rakhel e upozoripen so sas.

## Licenca

MIT — dikh o file LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Rezumato

API fără frontiere si jekh HTML file le dashboardosko le 52 widgeturenca (47 pe bi-love publice API plus 5 lokale instrumenturja save keren buti offline) (vremea, kosmosi, arta, lila, love, dikhipen le parolako thaj aver), bi contosko thaj bi peskri telemetria. Aver sar le offline applicații andar kadava serialo, kamel internet te sikavel date. Trin widgeturi (vremea, NASA fotografia, ISS) lel-pe korkore kana phundrol, ako na si phandade ande Setarinen; sáko aver widget contactin peskri sursa numa kana mukhes pesko buton, thaj sáko sursa dikhel ti IP adresa. Le date sas testime numa le mock jevapenca; e puterea thaj le termenja le trećone API-ngere na si verificime. Licenca: MIT (dikh LICENSE).
