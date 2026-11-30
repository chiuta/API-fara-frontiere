# API fără frontiere — stacja odbiorcza · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna (2.0.1). 52 widżety; dostępność zewnętrznych API nie jest gwarantowana i nie została sprawdzona na prawdziwych serwerach.

**Offline:** częściowo. Interfejs, 5 narzędzi lokalnych i Request lab otwierają się offline po pierwszej wizycie (service worker); 47 kart API wymaga połączenia z siecią i kontaktuje się ze swoim źródłem dopiero po naciśnięciu przycisku (3 główne stacje dopiero po Twojej zgodzie).

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Pojedynczy plik HTML z 52 widżetami (47 opartych na publicznych API — pogoda, kosmos, sztuka, książki, kursy walut, sprawdzanie haseł itp. — oraz 5 narzędzi lokalnych działających offline), bez konta, bez własnej telemetrii i bez własnego serwera.

**Aplikacja online:** https://chiuta.github.io/API-fara-frontiere/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Strona-indeks „stacji": każda karta odpytuje darmowe publiczne API bezpośrednio z Twojej przeglądarki i wyświetla wynik. Nie ma żadnego serwera pośredniczącego prowadzonego przez autora. W przeciwieństwie do aplikacji offline z tej samej serii ta **wymaga internetu**, aby wyświetlać dane: sam plik nie zawiera danych, tylko interfejs.

Te 52 widżety są pogrupowane w 16 kategorii: Pogoda i środowisko, Kosmos, Zwierzęta, Sztuka i kultura, Rozrywka, Muzyka, Jedzenie i napoje, Finanse i krypto, Kraje i geografia, Słowa i wiedza, Humor i inspiracja, Bezpieczeństwo, Zdrowie, Tożsamość i dane testowe, Programowanie i narzędzia, Lokalne · bez sieci.

## Funkcje

Zweryfikowane w kodzie i w testach automatycznych z symulowanymi odpowiedziami (podczas weryfikacji nie mogłem korzystać z sieci zewnętrznej):

- **Nowość w 2.0.0 — Request lab (przycisk ⚗ w nagłówku):** lokalnie zapisywane kolekcje żądań GET, środowiska ze zmiennymi `{{name}}`, asercje odpowiedzi (status, czas, ścieżki JSON, typy, porównania, zawiera), uruchomienia łańcuchowe, w których wyodrębnione wartości zasilają następne żądanie, porównanie z poprzednim uruchomieniem, import/eksport JSON i cURL (tylko GET). Żądania mogą trafiać tylko do hostów już dozwolonych przez CSP (bez nowych hostów); nie są wysyłane żadne nagłówki ani treści. Import OpenAPI nie jest zawarty w tej wersji.
- 52 karty (47 online + 5 lokalnych), z wyszukiwaniem (bez względu na znaki diakrytyczne), filtrowaniem według kategorii i ulubionymi (★, przechowywane lokalnie).
- Każde żądanie ma limit czasu 12 s; w razie niepowodzenia karta wyświetla przyczynę (sieć niedostępna, przekroczono czas, HTTP nnn) oraz przycisk „Spróbuj ponownie". Przycisk żądania jest wyłączony, gdy żądanie trwa; Enter w polach uruchamia żądanie.
- Dane otrzymane z API są escapowane przed wyświetleniem; zewnętrzne linki są akceptowane tylko wtedy, gdy są `http(s)`.
- „Zhakowane hasło?": oblicza SHA-1 lokalnie i wysyła do Have I Been Pwned tylko pierwsze 5 znaków skrótu (k-anonimowość); hasło nigdy nie opuszcza przeglądarki.
- **Lokalne · bez sieci** (bez żądań, działają offline): generator haseł (`crypto.getRandomValues`, bez obciążenia statystycznego, szacowana entropia), UUID v4, skrót tekstu (SHA-256/384/512, SHA-1, Web Crypto — wymaga bezpiecznego kontekstu), czas Unix ↔ data, Base64 UTF-8; przycisk „Kopiuj".
- **Offline:** pasek ostrzeżenia, gdy nie masz połączenia (ze skrótem do kart lokalnych); przy błędzie sieci/przekroczeniu czasu karta pokazuje pod błędem ostatni udany wynik, przechowywany lokalnie jako tekst (opcjonalnie, można wyłączyć i usunąć w Ustawieniach; nie jest przechowywany dla „Zhakowane hasło?", „Mój adres IP" i kart lokalnych).
- Opcjonalny klucz NASA (Ustawienia ⚙), domyślnie `DEMO_KEY`.
- Motyw ciemny/jasny, Ustawienia, „Źródła i atrybucje".

## Instrukcja użytkownika

1. Otwórz stronę. Przy pierwszej wizycie nic nie jest kontaktowane: pasek pyta, czy 3 główne stacje (Pogoda teraz, Zdjęcie dnia NASA, ISS) mogą ładować się same. Twoja odpowiedź jest zapamiętywana i można ją zmienić w Ustawieniach ⚙; jeśli odmówisz, te karty ładują się tylko po naciśnięciu ich przycisku.
2. Wyszukaj kartę w górnym polu lub wybierz kategorię na pasku filtrów.
3. Wypełnij pole karty (miasto, imię, kod itp.), jeśli jest, i naciśnij **Receive** (lub Enter).
4. Jeśli pojawi się „Signal lost", naciśnij **Retry** albo spróbuj później: źródła zewnętrzne mogą być niedostępne lub ograniczać liczbę żądań.
5. Oznacz ulubione karty gwiazdką ★, aby pojawiały się jako pierwsze w swojej kategorii.
6. W Ustawieniach ⚙ możesz zapisać własny klucz NASA (darmowy, z api.nasa.gov) i wyłączyć automatyczne ładowanie; „Źródła i atrybucje" wymienia dostawców.

## Prywatność i sieć

- **Pamięć lokalna (`localStorage`):** `aff_theme` (motyw), `aff_favs` (ulubione), `aff_nasa_key` (klucz NASA, jawnym tekstem, jeśli go zapiszesz), `aff_auto_hero` (automatyczne ładowanie), `aff_last` (ostatni wynik kart, jako tekst, maks. 600 znaków na kartę) i `aff_keep_last` (opcja jego przechowywania). Nie są używane żadne pliki cookie, `sessionStorage` ani IndexedDB. Jeśli pamięć jest zablokowana (tryb prywatny), aplikacja działa bez niej.
- **Przy otwarciu żadne źródło nie jest kontaktowane, dopóki się nie zgodzisz.** Pasek zgody pyta, czy 3 główne stacje mogą startować same; dopiero po „Yes, automatically" (lub jeśli zapisałeś ten wybór w Ustawieniach) te źródła są kontaktowane przy każdym otwarciu: `geocoding-api.open-meteo.com` i `api.open-meteo.com` (miasto w karcie „Pogoda teraz", domyślnie Bukareszt), `api.nasa.gov` (Twój klucz lub `DEMO_KEY`; plus obraz z `apod.nasa.gov`) oraz `api.wheretheiss.at`. Zanim odpowiesz, i po „No", przy otwarciu nie jest wysyłane żadne żądanie (przetestowane w `tests/consent.test.mjs`, sieć zablokowana).
- **Wszystkie pozostałe karty kontaktują się ze swoim źródłem dopiero po naciśnięciu przycisku** w karcie. To, co wpiszesz (miasto, imię, numer VAT, VIN, kod kreskowy, tekst do kodu QR itp.), jest wysyłane do tego źródła; tekst do kodu QR trafia do `api.qrserver.com`.
- Każde kontaktowane źródło widzi Twój adres IP. Żądania są wysyłane bez plików cookie i bez nagłówka Referer.
- Strona ma `Content-Security-Policy` (meta); własny skrypt aplikacji jest dozwolony przez skrót SHA-256 (bez `'unsafe-inline'` w `script-src`), a `connect-src` to lista domen: `connect-src` zawiera dokładnie hosty wywoływane przez kod (zweryfikowane inwentaryzacją). Lista obrazów (`img-src`) obejmuje także hosty, na które wskazują odpowiedzi API (np. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); nie dało się tego potwierdzić bez dostępu do sieci.
- Hosty API: open-meteo (3 subdomeny), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Uprawnienia przeglądarki: brak.

## Ograniczenia i ostrzeżenia

- Aplikacja nie ma kontroli nad API: mogą przestać działać, zmienić format, ograniczyć liczbę żądań lub zwracać nieaktualne dane. Ze środowiska testowego nie mogłem zweryfikować dostępności, CORS, kluczy ani aktualnych limitów żadnego z nich; warunki każdego dostawcy należy sprawdzić bezpośrednio u źródła. Znane jako kruche/niezweryfikowane: Open Notify (tylko HTTP, niezabezpieczone), SpaceX-API (dane społeczności, możliwe, że nieaktualne), NumbersAPI, disease.sh (archiwum), CoinGecko i ipapi.co (limity dla dostępu bez klucza), TheMealDB/TheCocktailDB (publiczny klucz testowy).
- Dane w widżetach mają charakter informacyjny. **Ulotka leku (FDA):** tekst po angielsku, tylko dla produktów amerykańskich; nie jest poradą medyczną i nie zastępuje lekarza ani farmaceuty. **Kurs walut, kryptowaluty, VAT:** nie stanowią porady finansowej ani oficjalnego potwierdzenia. **Przewidywanie na podstawie imienia:** szacunek statystyczny, często błędny; nie używaj go do decyzji dotyczących ludzi.
- Obrazy z NASA, muzeów, TVmaze itp. mogą podlegać prawu autorskiemu lub własnym licencjom; karta NASA wyświetla informację o autorze, jeśli została podana. Zobacz „Źródła i atrybucje" w aplikacji.
- Widżet „Chuck Norris Fact" wyświetla absurdalne dowcipy pobrane z zewnętrznego API (kategoria „explicit" jest pomijana, filtrowanie nie jest gwarantowane).
- Zweryfikowano z symulowanymi odpowiedziami i z zablokowaną siecią, nie z prawdziwymi serwerami. Ta wersja nie była testowana z żadnym prawdziwym serwerem API i nie rości sobie żadnych twierdzeń co do ich dostępności.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce. Interfejs uruchamia się bez internetu, ale karty wyświetlają dane tylko przy połączeniu z internetem.

## Historia / Changelog

- 2.0.1 — 27.10.2026: dokumentacja dostosowana do kodu (zgoda przed załadowaniem 3 głównych stacji, już zaimplementowana), nowy `tests/consent.test.mjs`, wiersze Status / Offline. Szczegóły w CHANGELOG.md.
### 1.2.4 — 22.10.2026
- fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu

### 1.2.3 — 22.10.2026
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 1.2.1 — 22.10.2026
- Tytuł strony (document.title) podąża teraz za językiem interfejsu, zamiast zachowywać rumuński przyrostek.

### 1.1.0 — 14.10.2026
- Kopia zapasowa i etykietowanie danych (fff-kit).

### 12 października 2026 — wersja 1.0.4
- 1.2.2 — 22.10.2026: Pasek zgody, zanim stacje na stronie głównej (NASA APOD, ISS, pogoda) skontaktują się z osobami trzecimi (do czasu akceptacji nic nie jest żądane); NASA APOD buforowane na dzień; podpowiedź o DEMO_KEY tylko gdy używany jest DEMO_KEY; natywny alert() zastąpiony komunikatem na stronie; tekst ≥ 12 px, większe obszary dotykowe i brak przewijania poziomego przy 360 px.

- 1.0.4 — 12.10.2026: w aplikacji wyświetlana jest wersja i data ostatniej aktualizacji

### 11 października 2026 (trzeci przebieg) — wersja 1.0.3
- Automatyczne ładowanie 3 stacji nie startuje już, gdy przeglądarka zgłasza „offline" (bez zbędnych czerwonych błędów); odroczone żądania uruchamiają się raz po przywróceniu połączenia. Styl wydruku (tylko stacje, bez elementów sterujących). CSP: skrót przeliczony.

### 11 października 2026 (drugi przebieg) — wersja 1.0.2
- Nowa kategoria „Lokalne · bez sieci" z 5 narzędziami działającymi bez internetu (generator haseł, UUID v4, skrót, czas Unix, Base64); pasek offline; ostatni zapisany wynik pojawia się pod błędami sieci (opcjonalnie, z możliwością usunięcia); 52 widżety w 16 kategoriach; CSP: skrót przeliczony (bez nowych hostów).

### 11 października 2026
- Wersja 1.0.1 (wyświetlana w „O stacji").
- Dostępność: tytuł „API fără frontiere" jest teraz `<h1>`, a tytuły kart to `<h2>` (poprawna kolejność nagłówków); axe-core zgłasza 0 naruszeń przy 1280 i 360 px.
- CSP: `script-src` używa skrótu SHA-256 zamiast `'unsafe-inline'`.
- Okno „Źródła i atrybucje" wyraźnie zaznacza, że dostępności/formatu API nie dało się ponownie zweryfikować 11 października 2026 (brak dostępu do sieci); widżet „Zhakowane hasło?" został ponownie przetestowany z symulowaną odpowiedzią (działa).

**Źródła zweryfikowane 11.10.2026:** brak: stanu zewnętrznych API (NumbersAPI, disease.sh, SpaceX-API, ipapi.co itd.) nie dało się potwierdzić w źródłach pierwotnych 11.10.2026; lista zachowuje dotychczasowe ostrzeżenie.

## Licencja

MIT — zobacz plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

API fără frontiere to jednoplikowy panel HTML z 52 widżetami (47 opartych na darmowych publicznych API oraz 5 narzędzi lokalnych działających offline) (pogoda, kosmos, sztuka, książki, waluty, sprawdzanie wycieku hasła itp.), bez konta i bez własnej telemetrii. W przeciwieństwie do aplikacji offline z tej serii potrzebuje internetu, aby pokazać dane. Trzy widżety (pogoda, obraz NASA, ISS) ładują się automatycznie po otwarciu, chyba że wyłączono to w Ustawieniach; każdy inny widżet kontaktuje się ze swoim źródłem dopiero po naciśnięciu jego przycisku, a każde źródło widzi Twój adres IP. Dane testowano wyłącznie z symulowanymi odpowiedziami; dostępność i warunki zewnętrznych API nie są zweryfikowane. Licencja: MIT (zob. LICENSE).
