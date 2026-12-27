# Jurnal de modificări

## 2.2.2 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.2.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.2.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## 2.1.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.1.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.1.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.1.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.1.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.0.10 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.0.2 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.0.2 — 2026-11-02

Actualizare a surselor la 2026-11-02.

### Modificat
- SpaceX-API: depozitul `r-spacex/SpaceX-API` a fost arhivat de proprietar la 6 iunie 2026 (GitHub, citit direct); mențiunea a fost adăugată în nota cardurilor SpaceX și în lista „Surse și atribuiri”, în cele 8 limbi.

### Neschimbat
- Restul API-urilor nu au putut fi confirmate ca schimbate; blocul „Stare la 11 octombrie 2026” rămâne cu data lui (nu a fost reverificat integral). Frankfurter: v1 e marcat depreciat, dar rămâne disponibil „pe termen nedefinit” (frankfurter.dev); codul nu a fost schimbat.

## 2.0.1 — 2026-10-27

Recenzie 2026-10-27. Doar documentație și teste; codul aplicației nu a fost schimbat funcțional.

### Modificat
- README (EN, RO): descrierea de la deschidere era depășită. În cod, cele 3 stații principale pornesc doar după acord (bara `#aff-consent`, memorat în `aff_auto_hero`); textul spune acum acest lucru. Titlul README nu mai spune „v1.1.0”.
- Precizat că aplicația nu a fost testată cu servere reale de API (doar răspunsuri simulate / rețea blocată).

### Adăugat
- `tests/consent.test.mjs`: la prima deschidere, după refuz și după reîncărcare nu pleacă nicio cerere; după acord se încearcă doar sursele celor 3 stații.
- Linii „Stare” și „Offline” în README și metadate.

### Neschimbat
- Nimic șters; fără dependențe noi; lista `connect-src` din CSP neschimbată (hash-urile scripturilor recalculate).

Istoricul anterior (până la 2.0.0, 2026-10-26) este în secțiunea „Istoric / Changelog” din README.md.
