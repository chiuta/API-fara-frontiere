# API fără frontiere — prijamna stanica · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna (2.0.1). 52 widgeta; dostupnost API-ja trećih strana nije zajamčena i nije provjerena na stvarnim poslužiteljima.

**Izvan mreže:** djelomično. Sučelje, 5 lokalnih alata i laboratorij zahtjeva (Request lab) otvaraju se izvan mreže nakon prvog posjeta (service worker); 47 API kartica treba mrežnu vezu i kontaktira svoj izvor tek nakon što pritisnete gumb (3 glavne stanice tek nakon što pristanete).

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jedna HTML datoteka s 52 widgeta (47 preko javnih API-ja — vrijeme, svemir, umjetnost, knjige, tečajevi valuta, provjera lozinke itd. — i 5 lokalnih alata koji rade izvan mreže), bez računa, bez vlastite telemetrije i bez vlastitog poslužitelja.

**Aplikacija uživo:** https://chiuta.github.io/API-fara-frontiere/

![Snimka zaslona](screenshot.en.png)

## Što je to

Indeksna stranica „stanica”: svaka kartica izravno iz vašeg preglednika upućuje upit besplatnom javnom API-ju i prikazuje rezultat. Ne postoji posrednički poslužitelj koji vodi autor. Za razliku od aplikacija izvan mreže iz iste serije, ova **treba internet** za prikaz podataka: sama datoteka ne sadrži podatke, samo sučelje.

52 widgeta grupirana su u 16 kategorija: Vrijeme i okoliš, Svemir, Životinje, Umjetnost i kultura, Zabava, Glazba, Hrana i piće, Financije i kripto, Države i geografija, Riječi i znanje, Humor i inspiracija, Sigurnost, Zdravlje, Identitet i testni podaci, Razvoj i alati, Lokalno · bez mreže.

## Značajke

Provjereno u kodu i u automatiziranim testovima sa simuliranim odgovorima (tijekom provjere nisam mogao koristiti vanjsku mrežu):

- **Novo u 2.0.0 — Request lab (gumb ⚗ u zaglavlju):** lokalno spremljene zbirke GET zahtjeva, okruženja s varijablama `{{name}}`, provjere odgovora (status, vrijeme, JSON putanje, tipovi, usporedbe, sadržaj), lančana izvršavanja u kojima izdvojene vrijednosti hrane sljedeći zahtjev, usporedba s prethodnim izvršavanjem, uvoz/izvoz JSON-a i cURL-a (samo GET). Zahtjevi mogu ići samo na hostove koje CSP već dopušta (nema novih hostova); ne šalju se zaglavlja ni tijela. Uvoz OpenAPI-ja nije uključen u ovu verziju.
- 52 kartice (47 online + 5 lokalnih), s pretraživanjem (neovisno o dijakritičkim znakovima), filtriranjem po kategoriji i favoritima (★, čuvaju se lokalno).
- Svaki zahtjev ima vremensko ograničenje od 12 s; pri neuspjehu kartica prikazuje uzrok (mreža nedostupna, isteklo vrijeme, HTTP nnn) i gumb „Pokušaj ponovno”. Gumb zahtjeva onemogućen je dok je zahtjev u tijeku; Enter u poljima pokreće zahtjev.
- Podaci primljeni od API-ja escapeaju se prije prikaza; vanjske se poveznice prihvaćaju samo ako su `http(s)`.
- „Kompromitirana lozinka?”: SHA-1 izračunava lokalno i šalje Have I Been Pwned samo prvih 5 znakova sažetka (k-anonimnost); lozinka nikada ne napušta preglednik.
- **Lokalno · bez mreže** (bez zahtjeva, rade izvan mreže): generator lozinki (`crypto.getRandomValues`, bez pristranosti, procijenjena entropija), UUID v4, sažetak teksta (SHA-256/384/512, SHA-1, Web Crypto — zahtijeva siguran kontekst), Unix vrijeme ↔ datum, Base64 UTF-8; gumb „Kopiraj”.
- **Izvan mreže:** traka upozorenja kad nemate vezu (s prečacem do lokalnih kartica); pri mrežnoj pogrešci/isteku vremena kartica ispod pogreške prikazuje zadnji uspješan rezultat, lokalno spremljen kao tekst (neobavezno, može se isključiti i izbrisati u Postavkama; ne sprema se za „Kompromitirana lozinka?”, „Moja IP adresa” i lokalne kartice).
- Neobavezni NASA ključ (Postavke ⚙), prema zadanim postavkama `DEMO_KEY`.
- Tamna/svijetla tema, Postavke, „Izvori i atribucije”.

## Korisnički priručnik

1. Otvorite stranicu. Pri prvom posjetu ništa se ne kontaktira: traka pita smiju li se 3 glavne stanice (Vrijeme sada, NASA slika dana, ISS) učitati same. Vaš se odgovor pamti i može se promijeniti u Postavkama ⚙; ako odbijete, te se kartice učitavaju tek kad pritisnete njihov gumb.
2. Potražite karticu u gornjem polju ili odaberite kategoriju na traci filtra.
3. Ispunite polje kartice (grad, ime, kod itd.), ako ga ima, i pritisnite **Primi** (ili Enter).
4. Ako se pojavi „Signal izgubljen”, pritisnite **Pokušaj ponovno** ili pokušajte kasnije: izvori trećih strana mogu biti nedostupni ili ograničavati broj zahtjeva.
5. Označite omiljene kartice sa ★ kako bi se u svojoj kategoriji prikazivale prve.
6. U Postavkama ⚙ možete spremiti vlastiti NASA ključ (besplatan, s api.nasa.gov) i isključiti automatsko učitavanje; „Izvori i atribucije” navode pružatelje.

## Privatnost i mreža

- **Lokalna pohrana (`localStorage`):** `aff_theme` (tema), `aff_favs` (favoriti), `aff_nasa_key` (NASA ključ, u čistom tekstu, ako ga spremite), `aff_auto_hero` (automatsko učitavanje), `aff_last` (zadnji rezultat kartica, kao tekst, najviše 600 znakova po kartici) i `aff_keep_last` (opcija njegova čuvanja). Ne koriste se kolačići, `sessionStorage` ni IndexedDB. Ako je pohrana blokirana (privatni način rada), aplikacija radi bez nje.
- **Pri otvaranju se nijedan izvor ne kontaktira dok ne pristanete.** Traka pristanka pita smiju li se 3 glavne stanice pokrenuti same; tek nakon „Da, automatski” (ili ako ste taj izbor spremili u Postavkama) pri svakom se otvaranju kontaktiraju ovi izvori: `geocoding-api.open-meteo.com` i `api.open-meteo.com` (grad u kartici „Vrijeme sada”, prema zadanim postavkama Bukurešt), `api.nasa.gov` (vaš ključ ili `DEMO_KEY`; plus slika s `apod.nasa.gov`) i `api.wheretheiss.at`. Prije vašeg odgovora i nakon „Ne” pri otvaranju se ne šalje nijedan zahtjev (testirano u `tests/consent.test.mjs`, mreža blokirana).
- **Sve ostale kartice kontaktiraju svoj izvor tek nakon što pritisnete gumb** na kartici. Ono što upišete (grad, ime, PDV broj, VIN, crtični kod, tekst za QR kod itd.) šalje se tom izvoru; tekst za QR kod ide na `api.qrserver.com`.
- Svaki kontaktirani izvor vidi vašu IP adresu. Zahtjevi se šalju bez kolačića i bez zaglavlja Referer.
- Stranica ima `Content-Security-Policy` (meta); vlastita skripta aplikacije dopuštena je putem SHA-256 sažetka (bez `'unsafe-inline'` u `script-src`), a `connect-src` je popis domena: `connect-src` sadrži točno one hostove koje kod poziva (provjereno inventurom). Popis slika (`img-src`) uključuje i hostove na koje upućuju odgovori API-ja (npr. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); to se bez pristupa mreži nije moglo potvrditi.
- API hostovi: open-meteo (3 poddomene), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Dozvole preglednika: nema.

## Ograničenja i upozorenja

- Aplikacija nema kontrolu nad API-jima: mogu prestati raditi, promijeniti format, ograničiti broj zahtjeva ili vratiti zastarjele podatke. Iz testnog okruženja nisam mogao provjeriti dostupnost, CORS, ključeve ni trenutna ograničenja nijednog od njih; uvjete svakog pružatelja treba proučiti izravno na izvoru. Poznato kao krhko/neprovjereno: Open Notify (samo HTTP, nesigurno), SpaceX-API (podaci zajednice, moguće zastarjeli), NumbersAPI, disease.sh (arhiva), CoinGecko i ipapi.co (ograničenja za pristup bez ključa), TheMealDB/TheCocktailDB (javni testni ključ).
- Podaci u widgetima informativne su naravi. **Uputa o lijeku (FDA):** tekst na engleskom, samo za proizvode iz SAD-a; nije liječnički savjet i ne zamjenjuje liječnika ni ljekarnika. **Tečaj, kriptovalute, PDV:** nije financijski savjet ni službena potvrda. **Predviđanje prema imenu:** statistička procjena, često pogrešna; ne koristite je za odluke o ljudima.
- Slike s NASA-e, iz muzeja, TVmazea itd. mogu podlijegati autorskim pravima ili vlastitim licencijama; NASA kartica prikazuje navođenje autora kad je dostavljeno. Pogledajte „Izvori i atribucije” u aplikaciji.
- Widget „Chuck Norris činjenica” prikazuje apsurdne šale preuzete iz API-ja treće strane (kategorija „explicit” izbjegava se, filtriranje nije zajamčeno).
- Provjereno sa simuliranim odgovorima i s blokiranom mrežom, a ne sa stvarnim poslužiteljima. Ova verzija nije testirana ni na jednom stvarnom API poslužitelju i ne iznosi nikakve tvrdnje o njihovoj dostupnosti.

## Lokalno pokretanje / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku. Sučelje se pokreće bez interneta, ali kartice prikazuju podatke samo uz internetsku vezu.

## Povijest / Dnevnik promjena

- 2.0.1 — 2026-10-27: dokumentacija usklađena s kodom (pristanak prije učitavanja 3 glavne stanice, već implementiran), novi `tests/consent.test.mjs`, retci Status / Izvan mreže. Pojedinosti u CHANGELOG.md.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dodirne površine i minimalna veličina teksta

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga

### 1.2.1 — 2026-10-22
- Naslov stranice (document.title) sada prati jezik sučelja umjesto da zadrži rumunjski nastavak.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 12. listopada 2026. — verzija 1.0.4
- 1.2.2 — 2026-10-22: Banner pristanka prije nego što stanice na početnoj stranici (NASA APOD, ISS, vrijeme) kontaktiraju treće strane (dok se ne prihvati, ništa se ne traži); NASA APOD sprema se u predmemoriju po danu; savjet o DEMO_KEY samo kad se koristi DEMO_KEY; izvorni alert() zamijenjen obavijesti na stranici; tekst ≥ 12 px, veće dodirne površine i bez vodoravnog preljevanja pri 360 px.

- 1.0.4 — 2026-10-12: u aplikaciji se prikazuju verzija i datum zadnjeg ažuriranja

### 11. listopada 2026. (treći prolaz) — verzija 1.0.3
- Automatsko učitavanje 3 stanice više ne počinje dok preglednik javlja „izvan mreže” (bez nepotrebnih crvenih pogrešaka); odgođeni zahtjevi izvršavaju se pri ponovnom povezivanju. Stil za ispis (samo stanice, bez kontrola). CSP: sažetak ponovno izračunat.

### 11. listopada 2026. (drugi prolaz) — verzija 1.0.2
- Nova kategorija „Lokalno · bez mreže” s 5 alata koji rade bez interneta (generator lozinki, UUID v4, sažetak, Unix vrijeme, Base64); traka izvan mreže; zadnji spremljeni rezultat pojavljuje se ispod mrežnih pogrešaka (neobavezno, može se izbrisati); 52 widgeta u 16 kategorija; CSP: sažetak ponovno izračunat (nema novih hostova).

### 11. listopada 2026.
- Verzija 1.0.1 (prikazana u „O stanici”).
- Pristupačnost: naslov „API fără frontiere” sada je `<h1>`, a naslovi kartica `<h2>` (ispravan redoslijed naslova); axe-core javlja 0 povreda pri 1280 i 360 px.
- CSP: `script-src` koristi SHA-256 sažetak umjesto `'unsafe-inline'`.
- Prozor „Izvori i atribucije” izričito navodi da se dostupnost/format API-ja nisu mogli ponovno provjeriti 11. listopada 2026. (bez pristupa mreži); widget „Kompromitirana lozinka?” ponovno je testiran sa simuliranim odgovorom (radi).

**Izvori provjereni 11.10.2026.:** nijedan: stanje API-ja trećih strana (NumbersAPI, disease.sh, SpaceX-API, ipapi.co itd.) nije se moglo potvrditi iz primarnih izvora 11.10.2026.; popis zadržava postojeće upozorenje.

## Licencija

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

API fără frontiere je HTML nadzorna ploča u jednoj datoteci s 52 widgeta (47 preko besplatnih javnih API-ja plus 5 lokalnih alata koji rade izvan mreže) (vrijeme, svemir, umjetnost, knjige, valuta, provjera curenja lozinke itd.), bez računa i bez vlastite telemetrije. Za razliku od aplikacija izvan mreže iz ove serije, treba internet za prikaz podataka. Tri widgeta (vrijeme, NASA slika, ISS) učitavaju se automatski pri otvaranju osim ako to nije isključeno u Postavkama; svaki drugi widget kontaktira svoj izvor tek kad pritisnete njegov gumb, a svaki izvor vidi vašu IP adresu. Podaci su testirani samo sa simuliranim odgovorima; dostupnost i uvjeti API-ja trećih strana nisu provjereni. Licencija: MIT (vidi LICENSE).
