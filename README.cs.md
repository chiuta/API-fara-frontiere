# API fără frontiere — přijímací stanice · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní (2.0.1). 52 widgetů; dostupnost API třetích stran není zaručena a nebyla ověřena na skutečných serverech.

**Offline:** částečně. Rozhraní, 5 místních nástrojů a Request lab se po první návštěvě otevřou offline (service worker); 47 karet API vyžaduje připojení k síti a kontaktuje svůj zdroj až po stisknutí tlačítka (3 hlavní stanice až poté, co s tím souhlasíte).

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jediný soubor HTML s 52 widgety (47 nad veřejnými API — počasí, vesmír, umění, knihy, směnné kurzy, kontrola hesla atd. — a 5 místních nástrojů, které fungují offline), bez účtu, bez vlastní telemetrie a bez vlastního serveru.

**Živá aplikace:** https://chiuta.github.io/API-fara-frontiere/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Rozcestník „stanic": každá karta se dotazuje volného veřejného API přímo z vašeho prohlížeče a zobrazí výsledek. Neexistuje žádný zprostředkující server provozovaný autorem. Na rozdíl od offline aplikací ze stejné série tato **potřebuje internet**, aby zobrazila data: samotný soubor data neobsahuje, jen rozhraní.

Těch 52 widgetů je rozděleno do 16 kategorií: Počasí a životní prostředí, Vesmír, Zvířata, Umění a kultura, Zábava, Hudba, Jídlo a pití, Finance a krypto, Země a zeměpis, Slova a vědění, Humor a inspirace, Bezpečnost, Zdraví, Identita a testovací data, Vývoj a nástroje, Místní · bez sítě.

## Funkce

Ověřeno v kódu a v automatizovaných testech s napodobenými odpověďmi (při ověřování jsem nemohl použít vnější síť):

- **Novinka ve verzi 2.0.0 — Request lab (tlačítko ⚗ v záhlaví):** lokálně ukládané kolekce požadavků GET, prostředí s proměnnými `{{name}}`, kontroly odpovědí (stav, čas, cesty JSON, typy, porovnání, obsahuje), řetězené běhy, kde extrahované hodnoty vstupují do dalšího požadavku, porovnání s předchozím během, import/export JSON a cURL (pouze GET). Požadavky mohou mířit jen na hostitele, které CSP již povoluje (žádní noví hostitelé); neodesílají se žádné hlavičky ani těla. Import OpenAPI není v této verzi zahrnut.
- 52 karet (47 online + 5 místních), s vyhledáváním (bez ohledu na diakritiku), filtrováním podle kategorie a oblíbenými (★, uloženy lokálně).
- Každý požadavek má časový limit 12 s; při selhání karta zobrazí příčinu (síť nedostupná, vypršel čas, HTTP nnn) a tlačítko „Zkusit znovu". Tlačítko požadavku je během probíhajícího požadavku zakázáno; Enter v polích požadavek spustí.
- Data přijatá z API se před zobrazením escapují; externí odkazy se přijímají jen tehdy, jsou-li `http(s)`.
- „Kompromitované heslo?": lokálně vypočítá SHA-1 a do Have I Been Pwned odešle pouze prvních 5 znaků hashe (k-anonymita); heslo prohlížeč nikdy neopustí.
- **Místní · bez sítě** (žádné požadavky, fungují offline): generátor hesel (`crypto.getRandomValues`, bez zkreslení, odhadnutá entropie), UUID v4, hash textu (SHA-256/384/512, SHA-1, Web Crypto — vyžaduje zabezpečený kontext), Unixový čas ↔ datum, Base64 UTF-8; tlačítko „Kopírovat".
- **Offline:** varovný pruh, když nemáte připojení (s odkazem na místní karty); při chybě sítě či vypršení času karta pod chybou zobrazí poslední úspěšný výsledek uložený lokálně jako text (volitelné, lze vypnout a smazat v Nastavení; neukládá se u „Kompromitované heslo?", „Moje IP adresa" a místních karet).
- Volitelný klíč NASA (Nastavení ⚙), ve výchozím stavu `DEMO_KEY`.
- Tmavý/světlý motiv, Nastavení, „Zdroje a atribuce".

## Uživatelská příručka

1. Otevřete stránku. Při první návštěvě se nekontaktuje nic: pruh se zeptá, zda se smějí 3 hlavní stanice (Počasí nyní, Obrázek dne NASA, ISS) načítat samy. Vaše odpověď se zapamatuje a lze ji změnit v Nastavení ⚙; pokud odmítnete, tyto karty se načtou až po stisknutí jejich tlačítka.
2. Vyhledejte kartu v horním poli nebo vyberte kategorii v pruhu filtrů.
3. Vyplňte pole karty (město, jméno, kód atd.), pokud nějaké je, a stiskněte **Receive** (nebo Enter).
4. Pokud se objeví „Signal lost", stiskněte **Retry** nebo to zkuste později: zdroje třetích stran mohou být nedostupné nebo mohou omezovat počet požadavků.
5. Oblíbené karty označte ★, aby se ve své kategorii zobrazovaly jako první.
6. V Nastavení ⚙ si můžete uložit vlastní klíč NASA (zdarma, z api.nasa.gov) a vypnout automatické načítání; „Zdroje a atribuce" uvádí poskytovatele.

## Soukromí a síť

- **Místní úložiště (`localStorage`):** `aff_theme` (motiv), `aff_favs` (oblíbené), `aff_nasa_key` (klíč NASA, ve formě prostého textu, pokud jej uložíte), `aff_auto_hero` (automatické načítání), `aff_last` (poslední výsledek karet jako text, max. 600 znaků na kartu) a `aff_keep_last` (volba jeho uchování). Nepoužívají se žádné cookies, `sessionStorage` ani IndexedDB. Je-li úložiště zablokováno (soukromý režim), aplikace funguje i bez něj.
- **Při otevření se nekontaktuje žádný zdroj, dokud nesouhlasíte.** Pruh se souhlasem se ptá, zda se 3 hlavní stanice smějí spustit samy; teprve po „Yes, automatically" (nebo pokud jste tuto volbu uložili v Nastavení) se při každém otevření kontaktují tyto zdroje: `geocoding-api.open-meteo.com` a `api.open-meteo.com` (město v kartě „Počasí nyní", ve výchozím stavu Bukurešť), `api.nasa.gov` (váš klíč nebo `DEMO_KEY`; plus obrázek z `apod.nasa.gov`) a `api.wheretheiss.at`. Než odpovíte, a po „No" se při otevření neodešle žádný požadavek (testováno v `tests/consent.test.mjs`, síť zablokována).
- **Všechny ostatní karty kontaktují svůj zdroj až po stisknutí tlačítka** v kartě. To, co napíšete (město, jméno, DIČ, VIN, čárový kód, text pro QR kód atd.), se odešle tomuto zdroji; text pro QR kód jde na `api.qrserver.com`.
- Každý kontaktovaný zdroj vidí vaši IP adresu. Požadavky se odesílají bez cookies a bez hlavičky Referer.
- Stránka má `Content-Security-Policy` (meta); vlastní skript aplikace je povolen pomocí hashe SHA-256 (v `script-src` není `'unsafe-inline'`) a `connect-src` je seznam domén: `connect-src` obsahuje přesně ty hostitele, které kód volá (ověřeno inventurou). Seznam obrázků (`img-src`) zahrnuje také hostitele, na které odkazují odpovědi API (např. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); to nebylo možné potvrdit bez přístupu k síti.
- Hostitelé API: open-meteo (3 subdomény), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Oprávnění prohlížeče: žádná.

## Omezení a upozornění

- Aplikace nemá nad API žádnou kontrolu: mohou přestat fungovat, změnit formát, omezit počet požadavků nebo vracet zastaralá data. Z testovacího prostředí jsem nemohl ověřit dostupnost, CORS, klíče ani aktuální limity žádného z nich; podmínky každého poskytovatele je třeba zjistit přímo u zdroje. Známé jako křehké/neověřené: Open Notify (pouze HTTP, nezabezpečené), SpaceX-API (komunitní data, možná zastaralá), NumbersAPI, disease.sh (archiv), CoinGecko a ipapi.co (limity pro přístup bez klíče), TheMealDB/TheCocktailDB (veřejný testovací klíč).
- Data ve widgetech jsou informativní. **Příbalový leták léku (FDA):** text v angličtině, pouze pro americké produkty; není to lékařská rada a nenahrazuje lékaře ani lékárníka. **Směnný kurz, kryptoměny, DPH:** nejde o finanční poradenství ani oficiální potvrzení. **Předpověď podle křestního jména:** statistický odhad, často chybný; nepoužívejte jej k rozhodování o lidech.
- Obrázky z NASA, muzeí, TVmaze atd. mohou podléhat autorským právům nebo vlastním licencím; karta NASA zobrazuje uvedení autora, je-li poskytnuto. Viz „Zdroje a atribuce" v aplikaci.
- Widget „Chuck Norris Fact" zobrazuje absurdní vtipy převzaté z API třetí strany (kategorii „explicit" se vyhýbá, filtrování však není zaručeno).
- Ověřeno s napodobenými odpověďmi a s blokovanou sítí, nikoli se skutečnými servery. Tato verze nebyla testována proti žádnému skutečnému serveru API a netvrdí nic o jejich dostupnosti.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči. Rozhraní se spustí bez internetu, ale karty zobrazují data jen s připojením k internetu.

## Historie / Changelog

- 2.0.1 — 27. 10. 2026: dokumentace sladěna s kódem (souhlas před načtením 3 hlavních stanic, již implementováno), nový `tests/consent.test.mjs`, řádky Status / Offline. Podrobnosti v CHANGELOG.md.
### 1.2.4 — 22. 10. 2026
- fff-kit 1.1.4: dotykové cíle a minimální velikost textu

### 1.2.3 — 22. 10. 2026
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu

### 1.2.1 — 22. 10. 2026
- Název stránky (document.title) nyní sleduje jazyk rozhraní, místo aby si ponechával rumunskou příponu.

### 1.1.0 — 14. 10. 2026
- Záloha a označování dat (fff-kit).

### 12. října 2026 — verze 1.0.4
- 1.2.2 — 22. 10. 2026: Lišta se souhlasem dříve, než stanice na úvodní stránce (NASA APOD, ISS, počasí) osloví třetí strany (dokud není přijata, nic se nepožaduje); NASA APOD ukládán do mezipaměti na den; nápověda k DEMO_KEY jen tehdy, když se DEMO_KEY používá; nativní alert() nahrazen oznámením na stránce; text ≥ 12 px, větší cíle a žádné vodorovné přetékání při 360 px.

- 1.0.4 — 12. 10. 2026: v aplikaci se zobrazuje verze a datum poslední aktualizace

### 11. října 2026 (třetí průchod) — verze 1.0.3
- Automatické načítání 3 stanic se již nespouští, když prohlížeč hlásí „offline" (žádné zbytečné červené chyby); odložené požadavky se spustí jednou po obnovení připojení. Styl tisku (jen stanice, bez ovládacích prvků). CSP: hash přepočítán.

### 11. října 2026 (druhý průchod) — verze 1.0.2
- Nová kategorie „Místní · bez sítě" s 5 nástroji, které fungují bez internetu (generátor hesel, UUID v4, hash, Unixový čas, Base64); offline pruh; poslední uložený výsledek se zobrazuje pod chybami sítě (volitelné, lze smazat); 52 widgetů v 16 kategoriích; CSP: hash přepočítán (žádní noví hostitelé).

### 11. října 2026
- Verze 1.0.1 (zobrazená v „O stanici").
- Přístupnost: nadpis „API fără frontiere" je nyní `<h1>` a nadpisy karet jsou `<h2>` (správné pořadí nadpisů); axe-core hlásí 0 porušení při 1280 a 360 px.
- CSP: `script-src` používá hash SHA-256 místo `'unsafe-inline'`.
- Okno „Zdroje a atribuce" výslovně uvádí, že dostupnost/formát API nebylo možné 11. října 2026 znovu ověřit (bez přístupu k síti); widget „Kompromitované heslo?" byl znovu otestován s napodobenou odpovědí (funguje).

**Zdroje ověřené 11. 10. 2026:** žádné: stav API třetích stran (NumbersAPI, disease.sh, SpaceX-API, ipapi.co atd.) nebylo možné 11. 10. 2026 potvrdit z primárních zdrojů; seznam si ponechává stávající upozornění.

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

API fără frontiere je jednosouborový HTML panel s 52 widgety (47 nad bezplatnými veřejnými API plus 5 místních nástrojů, které fungují offline) (počasí, vesmír, umění, knihy, měny, kontrola úniku hesla atd.), bez účtu a bez vlastní telemetrie. Na rozdíl od offline aplikací v této sérii potřebuje k zobrazení dat internet. Tři widgety (počasí, obrázek NASA, ISS) se při otevření načtou automaticky, pokud to není vypnuto v Nastavení; každý další widget kontaktuje svůj zdroj, až když stisknete jeho tlačítko, a každý zdroj vidí vaši IP adresu. Data byla testována pouze s napodobenými odpověďmi; dostupnost a podmínky API třetích stran nejsou ověřeny. Licence: MIT (viz LICENSE).
