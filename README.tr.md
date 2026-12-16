# API fără frontiere — alıcı istasyon · v2.0.1

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı (2.0.1). 52 widget; üçüncü taraf API'lerin erişilebilirliği garanti edilmez ve gerçek sunucularda denetlenmemiştir.

**Çevrimdışı:** kısmen. Arayüz, 5 yerel araç ve İstek laboratuvarı (Request lab) ilk ziyaretten sonra çevrimdışı açılır (service worker); 47 API kartı ağ bağlantısı gerektirir ve kaynağıyla yalnızca düğmeye bastıktan sonra iletişime geçer (3 ana istasyon yalnızca siz onay verdikten sonra).

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

52 widget içeren tek bir HTML dosyası (47'si genel API'ler üzerinden — hava durumu, uzay, sanat, kitaplar, döviz kurları, parola denetimi vb. — ve 5'i çevrimdışı çalışan yerel araç), hesapsız, kendi telemetrisi olmadan ve kendi sunucusu olmadan.

**Canlı uygulama:** https://chiuta.github.io/API-fara-frontiere/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

"İstasyonlardan" oluşan bir dizin sayfası: her kart ücretsiz bir genel API'yi doğrudan tarayıcınızdan sorgular ve sonucu gösterir. Yazar tarafından işletilen aracı bir sunucu yoktur. Aynı serideki çevrimdışı uygulamalardan farklı olarak bu uygulama verileri göstermek için **internet gerektirir**: dosyanın kendisi veriyi değil, yalnızca arayüzü içerir.

52 widget 16 kategoride gruplanmıştır: Hava Durumu ve Çevre, Uzay, Hayvanlar, Sanat ve Kültür, Eğlence, Müzik, Yeme İçme, Finans ve Kripto, Ülkeler ve Coğrafya, Sözcükler ve Bilgi, Mizah ve İlham, Güvenlik, Sağlık, Kimlik ve Test Verileri, Geliştirme ve Yardımcı Araçlar, Yerel · ağsız.

## Özellikler

Kodda ve sahte (mock) yanıtlarla yapılan otomatik testlerde doğrulanmıştır (doğrulama sırasında dış ağı kullanamadım):

- **2.0.0'da yeni — İstek laboratuvarı (başlıktaki ⚗ düğmesi):** yerel olarak kaydedilen GET istek koleksiyonları, `{{name}}` değişkenli ortamlar, yanıt doğrulamaları (durum, süre, JSON yolları, türler, karşılaştırmalar, içerir), çıkarılan değerlerin sonraki isteği beslediği zincirleme çalıştırmalar, önceki çalıştırmayla karşılaştırma, JSON ve cURL (yalnızca GET) içe/dışa aktarma. İstekler yalnızca CSP tarafından zaten izin verilen ana bilgisayarlara gidebilir (yeni ana bilgisayar yok); hiçbir başlık veya gövde gönderilmez. OpenAPI içe aktarma bu sürümde yoktur.
- Arama (aksan işaretlerine duyarsız), kategoriye ve sık kullanılanlara göre filtreleme (★, yerel olarak saklanır) özellikli 52 kart (47 çevrimiçi + 5 yerel).
- Her isteğin 12 sn zaman aşımı vardır; hata durumunda kart nedeni gösterir (ağ kullanılamıyor, zaman aşımı, HTTP nnn) ve bir "Yeniden dene" düğmesi sunar. İstek sürerken istek düğmesi devre dışıdır; alanlarda Enter tuşu isteği tetikler.
- API'lerden alınan veriler gösterilmeden önce kaçışlanır (escape); dış bağlantılar yalnızca `http(s)` ise kabul edilir.
- "Güvenliği ihlal edilmiş parola mı?": SHA-1'i yerel olarak hesaplar ve karmanın yalnızca ilk 5 karakterini Have I Been Pwned'e gönderir (k-anonimlik); parola tarayıcıdan asla çıkmaz.
- **Yerel · ağsız** (istek yok, çevrimdışı çalışır): parola oluşturucu (`crypto.getRandomValues`, yanlılıksız, tahmini entropi), UUID v4, metin karması (SHA-256/384/512, SHA-1, Web Crypto — güvenli bağlam gerektirir), Unix zamanı ↔ tarih, Base64 UTF-8; "Kopyala" düğmesi.
- **Çevrimdışı:** bağlantınız olmadığında bir uyarı çubuğu (yerel kartlara kısayolla); bir ağ hatasında/zaman aşımında kart, hatanın altında yerel olarak metin biçiminde saklanan son başarılı sonucu gösterir (isteğe bağlı, Ayarlar'dan kapatılıp silinebilir; "Güvenliği ihlal edilmiş parola mı?", "IP adresim" ve yerel kartlar için saklanmaz).
- İsteğe bağlı NASA anahtarı (Ayarlar ⚙), varsayılan olarak `DEMO_KEY`.
- Koyu/açık tema, Ayarlar, "Kaynaklar ve atıflar".

## Kullanım kılavuzu

1. Sayfayı açın. İlk ziyarette hiçbir yere bağlanılmaz: bir çubuk, 3 ana istasyonun (Şimdiki hava, NASA Günün Resmi, ISS) kendiliğinden yüklenip yüklenemeyeceğini sorar. Yanıtınız hatırlanır ve Ayarlar ⚙'dan değiştirilebilir; reddederseniz bu kartlar yalnızca düğmelerine bastığınızda yüklenir.
2. Üstteki alanda bir kart arayın veya filtre çubuğundan bir kategori seçin.
3. Varsa kartın alanını (şehir, ad, kod vb.) doldurun ve **Al**'a (veya Enter'a) basın.
4. "Sinyal kayboldu" görünürse **Yeniden dene**'ye basın veya daha sonra deneyin: üçüncü taraf kaynaklar kullanılamıyor olabilir veya istek sınırı uygulayabilir.
5. Sevdiğiniz kartları ★ ile işaretleyin; böylece kendi kategorilerinde ilk sırada görünürler.
6. Ayarlar ⚙'da kendi NASA anahtarınızı (ücretsiz, api.nasa.gov'dan) kaydedebilir ve otomatik yüklemeyi kapatabilirsiniz; "Kaynaklar ve atıflar" sağlayıcıları listeler.

## Gizlilik ve ağ

- **Yerel depolama (`localStorage`):** `aff_theme` (tema), `aff_favs` (sık kullanılanlar), `aff_nasa_key` (NASA anahtarı, kaydederseniz düz metin olarak), `aff_auto_hero` (otomatik yükleme), `aff_last` (kartların son sonucu, metin olarak, kart başına en çok 600 karakter) ve `aff_keep_last` (bunu saklama seçeneği). Çerez, `sessionStorage` veya IndexedDB kullanılmaz. Depolama engellenmişse (gizli mod), uygulama onsuz çalışır.
- **Siz onay verene kadar açılışta hiçbir kaynakla iletişime geçilmez.** Bir onay çubuğu, 3 ana istasyonun kendiliğinden başlayıp başlayamayacağını sorar; yalnızca "Evet, otomatik olarak" yanıtından sonra (veya bu seçimi Ayarlar'da kaydettiyseniz) bu kaynaklarla her açılışta iletişime geçilir: `geocoding-api.open-meteo.com` ve `api.open-meteo.com` ("Şimdiki hava" kartındaki şehir, varsayılan Bükreş), `api.nasa.gov` (anahtarınız veya `DEMO_KEY`; ayrıca `apod.nasa.gov`'dan görüntü) ve `api.wheretheiss.at`. Siz yanıtlamadan önce ve "Hayır"dan sonra açılışta hiçbir istek gönderilmez (`tests/consent.test.mjs` içinde test edildi, ağ engelli).
- **Diğer tüm kartlar kaynaklarıyla yalnızca karttaki düğmeye bastığınızda iletişime geçer.** Yazdığınız şey (şehir, ad, KDV numarası, VIN, barkod, QR kodu için metin vb.) o kaynağa gönderilir; QR kodu metni `api.qrserver.com`'a gider.
- İletişime geçilen her kaynak IP adresinizi görür. İstekler çerezsiz ve Referer başlığı olmadan gönderilir.
- Sayfada bir `Content-Security-Policy` (meta) vardır; uygulamanın kendi betiğine SHA-256 karması ile izin verilir (`script-src` içinde `'unsafe-inline'` yok) ve `connect-src` bir alan adı listesidir: `connect-src`, kodun çağırdığı ana bilgisayarları tam olarak içerir (envanterle doğrulandı). Görüntü listesi (`img-src`) ayrıca API yanıtlarında görüntülerin belirtildiği ana bilgisayarları da içerir (ör. `image.tmdb.org`, `*.archive.org`, `raw.githubusercontent.com`); bunlar ağ erişimi olmadan doğrulanamadı.
- API ana bilgisayarları: open-meteo (3 alt alan adı), sunrise-sunset.org, nasa.gov, wheretheiss.at, open-notify.org, spacexdata.com, dog.ceo, catfact.ninja, randomfox.ca, artic.edu, metmuseum.org, openlibrary.org, ghibliapi.vercel.app, tvmaze.com, rickandmortyapi.com, pokeapi.co, deckofcardsapi.com, itunes.apple.com, themealdb.com, thecocktaildb.com, openfoodfacts.org, frankfurter.dev, coingecko.com, vatcomply.com, restcountries.com, date.nager.at, dictionaryapi.dev, ro/en.wikipedia.org, numbersapi.com, opentdb.com, jokeapi.dev, chucknorris.io, adviceslip.com, pwnedpasswords.com, api.fda.gov, disease.sh, genderize.io, agify.io, nationalize.io, randomuser.me, api.github.com, hacker-news.firebaseio.com, vpic.nhtsa.dot.gov, universities.hipolabs.com, ipapi.co.
- Tarayıcı izinleri: yok.

## Sınırlar ve uyarılar

- Uygulamanın API'ler üzerinde denetimi yoktur: çökebilirler, biçimlerini değiştirebilirler, istek sınırı uygulayabilirler veya eski veri döndürebilirler. Test ortamından hiçbirinin erişilebilirliğini, CORS'unu, anahtarlarını veya güncel sınırlarını doğrulayamadım; her sağlayıcının koşulları doğrudan kaynağından incelenmelidir. Kırılgan/doğrulanmamış olduğu bilinenler: Open Notify (yalnızca HTTP, güvensiz), SpaceX-API (topluluk verisi, güncel olmayabilir), NumbersAPI, disease.sh (arşiv), CoinGecko ve ipapi.co (anahtarsız erişimde sınırlar), TheMealDB/TheCocktailDB (genel test anahtarı).
- Widget'lardaki veriler bilgilendirme amaçlıdır. **İlaç prospektüsü (FDA):** metin İngilizcedir, yalnızca ABD ürünleri içindir; tıbbi tavsiye değildir ve doktorun veya eczacının yerini tutmaz. **Döviz kuru, kripto paralar, KDV:** finansal tavsiye veya resmi onay değildir. **Ada göre tahmin:** istatistiksel bir tahmindir, çoğu zaman yanlıştır; insanlarla ilgili kararlarda kullanmayın.
- NASA, müzeler, TVmaze vb. kaynaklardan gelen görüntüler telif hakkına veya kendi lisanslarına tabi olabilir; NASA kartı, sağlandığında kaynak bilgisini gösterir. Uygulamadaki "Kaynaklar ve atıflar" bölümüne bakın.
- "Chuck Norris Gerçeği" widget'ı, üçüncü taraf bir API'den alınan saçma şakaları gösterir ("explicit" kategorisinden kaçınılır, filtreleme garanti edilmez).
- Gerçek sunucularla değil, sahte yanıtlarla ve ağ engelliyken doğrulandı. Bu sürüm hiçbir gerçek API sunucusuna karşı test edilmemiştir ve erişilebilirlikleri hakkında hiçbir iddiada bulunmaz.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın. Arayüz internetsiz başlar, ancak kartlar yalnızca internet bağlantısıyla veri gösterir.

## Geçmiş / Değişiklik günlüğü

- 2.0.1 — 2026-10-27: belgeler kodla uyumlu hale getirildi (3 ana istasyon yüklenmeden önce onay, zaten uygulanmıştı), yeni `tests/consent.test.mjs`, Durum / Çevrimdışı satırları. Ayrıntılar CHANGELOG.md içinde.
### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama gaspına (clickjacking) karşı koruma

### 1.2.1 — 2026-10-22
- Sayfa başlığı (document.title) artık Romence son eki korumak yerine arayüz dilini izliyor.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 12 Ekim 2026 — sürüm 1.0.4
- 1.2.2 — 2026-10-22: Ön sayfa istasyonları (NASA APOD, ISS, hava durumu) üçüncü taraflarla iletişime geçmeden önce onay başlığı (kabul edilene kadar hiçbir şey istenmez); NASA APOD günlük önbelleğe alınır; DEMO_KEY ipucu yalnızca DEMO_KEY kullanılırken gösterilir; yerel alert() yerine sayfa içi bildirim; metin ≥ 12 px, daha büyük hedefler ve 360 px'te yatay taşma yok.

- 1.0.4 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir

### 11 Ekim 2026 (üçüncü geçiş) — sürüm 1.0.3
- 3 istasyonun otomatik yüklenmesi, tarayıcı "çevrimdışı" bildirirken artık başlamaz (gereksiz kırmızı hata yok); ertelenen istekler yeniden bağlanınca çalışır. Yazdırma stili (yalnızca istasyonlar, denetimler yok). CSP: karma yeniden hesaplandı.

### 11 Ekim 2026 (ikinci geçiş) — sürüm 1.0.2
- İnternetsiz çalışan 5 yardımcı araçla (parola oluşturucu, UUID v4, karma, Unix zamanı, Base64) yeni "Yerel · ağsız" kategorisi; çevrimdışı çubuğu; son kaydedilen sonuç ağ hatalarının altında görünür (isteğe bağlı, silinebilir); 16 kategoride 52 widget; CSP: karma yeniden hesaplandı (yeni ana bilgisayar yok).

### 11 Ekim 2026
- Sürüm 1.0.1 ("İstasyon hakkında" bölümünde gösterilir).
- Erişilebilirlik: "API fără frontiere" başlığı artık bir `<h1>`, kart başlıkları ise `<h2>` (doğru başlık sırası); axe-core 1280 ve 360 px'te 0 ihlal bildiriyor.
- CSP: `script-src`, `'unsafe-inline'` yerine bir SHA-256 karması kullanır.
- "Kaynaklar ve atıflar" penceresi, API'lerin erişilebilirliğinin/biçiminin 11 Ekim 2026'da yeniden doğrulanamadığını açıkça belirtir (ağ erişimi yok); "Güvenliği ihlal edilmiş parola mı?" widget'ı sahte bir yanıtla yeniden test edildi (çalışıyor).

**11.10.2026'da doğrulanan kaynaklar:** hiçbiri: üçüncü taraf API'lerin (NumbersAPI, disease.sh, SpaceX-API, ipapi.co vb.) durumu 11.10.2026'da birincil kaynaklardan doğrulanamadı; liste mevcut uyarıyı korur.

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

API fără frontiere, 52 widget'lı (ücretsiz genel API'ler üzerinden 47 ve çevrimdışı çalışan 5 yerel araç) (hava durumu, uzay, sanat, kitaplar, döviz, parola sızıntısı denetimi vb.) tek dosyalık bir HTML panosudur; hesapsızdır ve kendi telemetrisi yoktur. Bu serideki çevrimdışı uygulamalardan farklı olarak veri göstermek için internete ihtiyaç duyar. Üç widget (hava durumu, NASA resmi, ISS) Ayarlar'da kapatılmadıkça açılışta otomatik yüklenir; diğer her widget kaynağıyla yalnızca düğmesine bastığınızda iletişime geçer ve her kaynak IP adresinizi görür. Veriler yalnızca sahte yanıtlarla test edilmiştir; üçüncü taraf API'lerin erişilebilirliği ve koşulları doğrulanmamıştır. Lisans: MIT (bkz. LICENSE).
