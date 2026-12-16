# API fără frontiere — prijímacia stanica · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná (2.0.1). 52 miniaplikácií (widgetov); dostupnosť API tretích strán nie je zaručená a nebola overená na skutočných serveroch.

**Offline:** čiastočne. Rozhranie, 5 lokálnych nástrojov a laboratórium požiadaviek (Request lab) sa po prvej návšteve otvoria offline (service worker); 47 kariet API potrebuje sieťové pripojenie a svoj zdroj kontaktuje až po stlačení tlačidla (3 hlavné stanice až po vašom súhlase).

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jediný súbor HTML s 52 miniaplikáciami (47 cez verejné API — počasie, vesmír, umenie, knihy, výmenné kurzy, kontrola hesla atď. — a 5 lokálnych nástrojov, ktoré fungujú offline), bez účtu, bez vlastnej telemetrie a bez vlastného servera.

**Živá aplikácia:** https://chiuta.github.io/API-fara-frontiere/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Indexová stránka „staníc“: každá karta sa priamo z vášho prehliadača dopytuje bezplatného verejného API a zobrazí výsledok. Neexistuje žiadny sprostredkovateľský server prevádzkovaný autorom. Na rozdiel od offline aplikácií z rovnakej série táto **potrebuje internet** na zobrazenie údajov: samotný súbor údaje neobsahuje, iba rozhranie.

52 miniaplikácií je zoskupených do 16 kategórií: Počasie a životné prostredie, Vesmír, Zvieratá, Umenie a kultúra, Zábava, Hudba, Jedlo a nápoje, Financie a krypto, Krajiny a geografia, Slová a poznanie, Humor a inšpirácia, Bezpečnosť, Zdravie, Identita a testovacie údaje, Vývoj a nástroje, Lokálne · bez siete.

## Funkcie

Overené v kóde a v automatizovaných testoch so simulovanými odpoveďami (pri overovaní som nemohol použiť externú sieť):

- **Novinka v 2.0.0 — Request lab (tlačidlo ⚗ v hlavičke):** lokálne uložené kolekcie požiadaviek GET, prostredia s premennými `{{name}}`, kontroly odpovedí (stav, čas, cesty JSON, typy, porovnania, obsah), reťazené spustenia, v ktorých extrahované hodnoty vstupujú do ďalšej požiadavky, porovnanie s predchádzajúcim spustením, import/export JSON a cURL (iba GET). Požiadavky môžu smerovať len na hostiteľov, ktorých CSP už povoľuje (žiadni noví hostitelia); neodosielajú sa hlavičky ani telá. Import OpenAPI v tejto verzii nie je zahrnutý.
- 52 kariet (47 online + 5 lokálnych) s vyhľadávaním (bez ohľadu na diakritiku), filtrovaním podľa kategórie a obľúbenými (★, uchovávané lokálne).
- Každá požiadavka má časový limit 12 s; pri zlyhaní karta zobrazí príčinu (sieť nedostupná, vypršal čas, HTTP nnn) a tlačidlo „Skúsiť znova“. Tlačidlo požiadavky je počas spracovania požiadavky zakázané; Enter v poliach požiadavku spustí.
- Údaje prijaté z API sa pred zobrazením escapujú; externé odkazy sa akceptujú iba ak sú `http(s)`.
- „Kompromitované heslo?“: SHA-1 vypočíta lokálne a službe Have I Been Pwned odošle iba prvých 5 znakov hašu (k-anonymita); heslo nikdy neopustí prehliadač.
- **Lokálne · bez siete** (žiadne požiadavky, fungujú offline): generátor hesiel (`crypto.getRandomValues`, bez skreslenia, odhadovaná entropia), UUID v4, haš textu (SHA-256/384/512, SHA-1, Web Crypto — vyžaduje zabezpečený kontext), Unixový čas ↔ dátum, Base64 UTF-8; tlačidlo „Kopírovať“.
- **Offline:** varovný pruh, keď nemáte pripojenie (so skratkou na lokálne karty); pri sieťovej chybe/vypršaní času karta pod chybou zobrazí posledný úspešný výsledok, uchovaný lokálne ako text (voliteľné, dá sa vypnúť a vymazať v Nastaveniach; neuchováva sa pre „Kompromitované heslo?“, „Moja IP adresa“ a lokálne karty).
- Voliteľný kľúč NASA (Nastavenia ⚙), predvolene `DEMO_KEY`.
- Tmavá/svetlá téma, Nastavenia, „Zdroje a pripisovanie autorstva“.

## Používateľská príručka

1. Otvorte stránku. Pri prvej návšteve sa nekontaktuje nič: pruh sa pýta, či sa 3 hlavné stanice (Počasie teraz, Obrázok dňa NASA, ISS) môžu načítať samy. Vaša odpoveď sa zapamätá a dá sa zmeniť v Nastaveniach ⚙; ak odmietnete, tieto karty sa načítajú, až keď stlačíte ich tlačidlo.
2. Vyhľadajte kartu v hornom poli alebo vyberte kategóriu na filtračnom paneli.
3. Vyplňte pole karty (mesto, meno, kód atď.), ak existuje, a stlačte **Prijať** (alebo Enter).
4. Ak sa zobrazí „Signál stratený“, stlačte **Skúsiť znova** alebo skúste neskôr: zdroje tretích strán môžu byť nedostupné alebo môžu obmedzovať počet požiadaviek.
5. Obľúbené karty označte ★, aby sa v rámci svojej kategórie zobrazovali ako prvé.
6. V Nastaveniach ⚙ môžete uložiť vlastný kľúč NASA (bezplatný, z api.nasa.gov) a vypnúť automatické načítanie; „Zdroje a pripisovanie autorstva“ uvádzajú poskytovateľov.

## Súkromie a sieť

- **Lokálne úložisko (`localStorage`):** `aff_theme` (téma), `aff_favs` (obľúbené), `aff_nasa_key` (kľúč NASA, v čitateľnom texte, ak ho uložíte), `aff_auto_hero` (automatické načítanie), `aff_last` (posledný výsledok kariet, ako text, max. 600 znakov na kartu) a `aff_keep_last` (voľba jeho uchovávania). Nepoužívajú sa cookies, `sessionStorage` ani IndexedDB. Ak je úložisko zablokované (súkromný režim), aplikácia funguje bez neho.
- **Pri otvorení sa nekontaktuje žiaden zdroj, kým nesúhlasíte.** Pruh so súhlasom sa pýta, či sa môžu 3 hlavné stanice spustiť samy; až po „Áno, automaticky“ (alebo ak ste túto voľbu uložili v Nastaveniach) sa pri každom otvorení kontaktujú tieto zdroje: `geocoding-api.open-meteo.com` a `api.open-meteo.com` (mesto v karte „Počasie teraz“, predvolene Bukurešť), `api.nasa.gov` (váš kľúč alebo `DEMO_KEY`; plus obrázok z `apod.nasa.gov`) a `api.wheretheiss.at`. Pred vašou odpoveďou a po „Nie“ sa pri otvorení neodošle žiadna požiadavka (testované v `tests/consent.test.mjs`, sieť zablokovaná).
- **Všetky ostatné karty kontaktujú svoj zdroj až po stlačení tlačidla** na karte. To, čo napíšete (mesto, meno, IČ DPH, VIN, čiarový kód, text pre kód QR atď.), sa odošle tomuto zdroju; text pre kód QR ide na `api.qrserver.com`.
- Každý kontaktovaný zdroj vidí vašu IP adresu. Požiadavky sa odosielajú bez cookies a bez hlavičky Referer.
- Stránka má `Content-Security-Policy` (meta); vlastný skript aplikácie je povolený cez hašu SHA-256 (bez `'unsafe-inline'` v `script-src`) a `connect-src` je zoznam domén: `connect-src` obsahuje presne tých hostiteľov, ktorých kód volá (overené inventúrou). Zoznam obrázkov (`img-src`) zahŕňa aj hostiteľov, na ktorých odkazujú odpovede API (napr. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); toto sa bez prístupu k sieti nedalo potvrdiť.
- Hostitelia API: open-meteo (3 subdomény), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Povolenia prehliadača: žiadne.

## Obmedzenia a upozornenia

- Aplikácia nemá nad API kontrolu: môžu vypadnúť, zmeniť formát, obmedziť počet požiadaviek alebo vrátiť zastarané údaje. Z testovacieho prostredia som nemohol overiť dostupnosť, CORS, kľúče ani aktuálne limity žiadneho z nich; podmienky každého poskytovateľa treba preštudovať priamo pri zdroji. Známe ako krehké/neoverené: Open Notify (iba HTTP, nezabezpečené), SpaceX-API (komunitné údaje, možno zastarané), NumbersAPI, disease.sh (archív), CoinGecko a ipapi.co (limity pri prístupe bez kľúča), TheMealDB/TheCocktailDB (verejný testovací kľúč).
- Údaje v miniaplikáciách sú informatívne. **Písomná informácia o lieku (FDA):** text v angličtine, iba pre produkty z USA; nie je to lekárska rada a nenahrádza lekára ani lekárnika. **Výmenný kurz, kryptomeny, DPH:** nie je to finančná rada ani oficiálne potvrdenie. **Predpoveď podľa krstného mena:** štatistický odhad, často chybný; nepoužívajte ho na rozhodovanie o ľuďoch.
- Obrázky z NASA, múzeí, TVmaze atď. môžu podliehať autorským právam alebo vlastným licenciám; karta NASA zobrazuje uvedenie autorstva, ak je poskytnuté. Pozrite „Zdroje a pripisovanie autorstva“ v aplikácii.
- Miniaplikácia „Fakt o Chuckovi Norrisovi“ zobrazuje absurdné vtipy prevzaté z API tretej strany (kategória „explicit“ sa vynecháva, filtrovanie nie je zaručené).
- Overené so simulovanými odpoveďami a so zablokovanou sieťou, nie so skutočnými servermi. Táto verzia nebola testovaná na žiadnom skutočnom serveri API a nerobí žiadne tvrdenia o ich dostupnosti.

## Lokálne spustenie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači. Rozhranie sa spustí bez internetu, ale karty zobrazujú údaje iba s pripojením na internet.

## História / Zoznam zmien

- 2.0.1 — 2026-10-27: dokumentácia zosúladená s kódom (súhlas pred načítaním 3 hlavných staníc, už implementovaný), nový `tests/consent.test.mjs`, riadky Stav / Offline. Podrobnosti v CHANGELOG.md.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 so 600 000 iteráciami, ochrana proti clickjackingu

### 1.2.1 — 2026-10-22
- Titulok stránky (document.title) teraz sleduje jazyk rozhrania namiesto zachovania rumunskej prípony.

### 1.1.0 — 2026-10-14
- Zálohovanie a označovanie údajov (fff-kit).

### 12. októbra 2026 — verzia 1.0.4
- 1.2.2 — 2026-10-22: Banner so súhlasom predtým, než stanice na titulnej strane (NASA APOD, ISS, počasie) kontaktujú tretie strany (kým nie je prijatý, nič sa nevyžaduje); NASA APOD sa ukladá do vyrovnávacej pamäte na deň; upozornenie na DEMO_KEY iba vtedy, keď sa používa DEMO_KEY; natívny alert() nahradený upozornením na stránke; text ≥ 12 px, väčšie dotykové plochy a žiadne horizontálne pretekanie pri 360 px.

- 1.0.4 — 2026-10-12: v aplikácii sa zobrazuje verzia a dátum poslednej aktualizácie

### 11. októbra 2026 (tretí prechod) — verzia 1.0.3
- Automatické načítanie 3 staníc sa už nespúšťa, kým prehliadač hlási „offline“ (bez zbytočných červených chýb); odložené požiadavky sa vykonajú po opätovnom pripojení. Tlačový štýl (iba stanice, bez ovládacích prvkov). CSP: haš prepočítaný.

### 11. októbra 2026 (druhý prechod) — verzia 1.0.2
- Nová kategória „Lokálne · bez siete“ s 5 nástrojmi, ktoré fungujú bez internetu (generátor hesiel, UUID v4, haš, Unixový čas, Base64); offline pruh; posledný uložený výsledok sa zobrazuje pod sieťovými chybami (voliteľné, dá sa vymazať); 52 miniaplikácií v 16 kategóriách; CSP: haš prepočítaný (žiadni noví hostitelia).

### 11. októbra 2026
- Verzia 1.0.1 (zobrazená v „O stanici“).
- Prístupnosť: nadpis „API fără frontiere“ je teraz `<h1>` a nadpisy kariet sú `<h2>` (správne poradie nadpisov); axe-core hlási 0 porušení pri 1280 a 360 px.
- CSP: `script-src` používa haš SHA-256 namiesto `'unsafe-inline'`.
- Okno „Zdroje a pripisovanie autorstva“ výslovne uvádza, že dostupnosť/formát API sa 11. októbra 2026 nedali znova overiť (bez prístupu k sieti); miniaplikácia „Kompromitované heslo?“ bola znova otestovaná so simulovanou odpoveďou (funguje).

**Zdroje overené 11.10.2026:** žiadne: stav API tretích strán (NumbersAPI, disease.sh, SpaceX-API, ipapi.co atď.) sa 11.10.2026 nedal potvrdiť z primárnych zdrojov; zoznam si zachováva existujúce upozornenie.

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

API fără frontiere je jednosúborový HTML panel s 52 miniaplikáciami (47 cez bezplatné verejné API plus 5 lokálnych nástrojov, ktoré fungujú offline) (počasie, vesmír, umenie, knihy, mena, kontrola úniku hesla atď.), bez účtu a bez vlastnej telemetrie. Na rozdiel od offline aplikácií z tejto série potrebuje na zobrazenie údajov internet. Tri miniaplikácie (počasie, obrázok NASA, ISS) sa pri otvorení načítajú automaticky, pokiaľ to nevypnete v Nastaveniach; každá ďalšia miniaplikácia kontaktuje svoj zdroj až po stlačení svojho tlačidla a každý zdroj vidí vašu IP adresu. Údaje sa testovali iba so simulovanými odpoveďami; dostupnosť a podmienky API tretích strán nie sú overené. Licencia: MIT (pozri LICENSE).
