# Sandwich Box Bijeljina — Napomene za predaju

Jedan fajl, spreman za Netlify: **`index.html`** (čist HTML5 + CSS3 u `<style>` + vanilla JS u `<script>`, bez frameworka i bez build koraka — samo prevuci fajl na Netlify).

---

## 1. Šta je STVARNO potvrđeno istraživanjem (izvori navedeni)

| Podatak | Vrijednost | Izvor |
|---|---|---|
| Naziv | Sandwich Box | Instagram, Glovo, zvanični registar |
| Slogan | "Kuća najboljih sendviča u gradu" | Instagram bio (@sandwichbox.bn) |
| Adresa | Zmaj Jovina 5-38, 76300 Bijeljina | Zvanični registar firme (companywall.ba) + Glovo |
| Vlasnik | Luka Maletić | Zvanični registar firme (sole proprietorship, registrovano 5.1.2025) |
| Telefon (zvanično registrovan) | 065 911 271 | companywall.ba + Glovo (sr verzija) |
| Alternativni broj koji se pojavljuje | 065 745 735 | Glovo (hr verzija) / opšte pretrage vezane za Instagram |
| Instagram | [@sandwichbox.bn](https://www.instagram.com/sandwichbox.bn/) — cca 2000+ pratilaca | Instagram, Google pretraga |
| Dostava | Glovo, ocjena 99% pozitivnih porudžbina | Glovo stranica |
| Cijeli meni sa cijenama | Vidi tabelu ispod | Glovo stranica (juli 2026) |

⚠️ **VAŽNO — dva broja telefona**: u pretragama se pojavljuju **065 911 271** (iz zvaničnog registra firme, korišćen kao primarni na sajtu) i **065 745 735** (vezan za Instagram/opštije pretrage). Nisam mogao potvrditi da li je jedan zastario ili se koriste paralelno (npr. jedan za pozive, drugi za WhatsApp). **Prije objave sajta, pozvati oba i potvrditi koji je aktivan**, i po potrebi zamijeniti u `index.html` (broj se pojavljuje na više mjesta — pretraži `38765911271` i `065 911 271`).

### Meni sa Glova (stvarne cijene, juli 2026)

Sve stavke i cijene u meniju na sajtu su prepisane 1:1 sa Glovo stranice restorana — bestseleri, sendviči, tortilje, salate, pomfrit, slatki sendviči, posna ponuda i pića. Nisu izmišljane cijene niti nazivi.

---

## 2. Šta NIJE bilo javno dostupno → korišćeni su placeholderi

Sve niže navedeno je u kodu **jasno obilježeno HTML komentarom** `<!-- PLACEHOLDER: ... -->` na tačnom mjestu gdje se nalazi, tako da je lako pretražiti (Ctrl+F "PLACEHOLDER") i zamijeniti.

1. **Radno vrijeme** — nije pronađeno nigdje javno (ni Instagram, ni Google, ni Glovo ne navode tačne sate). Na sajtu je upisano **procijenjeno** radno vrijeme (Pon–Sub 09–22h, Ned 10–22h), tipično za ovaj tip objekta. **Obavezno potvrditi sa vlasnikom prije objave** — pojavljuje se u sekciji Lokacija i u footeru.
2. **Email adresa** — nije javno objavljena. Na sajtu je upisan **pretpostavljen** email `sandwichbox.bn@gmail.com` (po konvenciji Instagram handle-a), jasno označen kao pretpostavka i u prikazu na kontakt kartici ("Email — potvrditi").
3. **Facebook stranica** — nije pronađena zvanična/dedikovana Facebook stranica za ovaj biznis, pa **nije uključena** na sajtu (nema izmišljenog linka).
4. **Recenzije kupaca** — nisam mogao doći do stvarnog teksta Google/Instagram recenzija (Google Maps recenzije nisu dostupne preko pretrage bez direktnog pristupa mapi). Sekcija "Iskustva kupaca" sadrži **placeholder kartice** sa uglastim zagradama `[Ime kupca]` i primjer teksta — **obavezno zamijeniti stvarnim citatima** prije objave. Realan social proof broj (99% pozitivnih na Glovu) jeste stvaran i korišten na više mjesta.
5. **Tim/zaposleni** — potvrđeno je samo ime vlasnika (Luka Maletić, iz zvaničnog registra). Nema javno dostupnih podataka o drugim zaposlenima, pa su dodate **2 predložak kartice** sa `[Ime Prezime]` / `[Pozicija]` — čisto kao struktura koju treba popuniti kad klijent dostavi podatke. Avatari koriste inicijale (bez emoji-ja, bez izmišljenih tuđih fotografija).
6. **Fotografije** — Instagram/Facebook fotografije nije bilo moguće legalno preuzeti i koristiti bez dozvole (autorska prava, tehnička ograničenja scraping-a). **Sve fotografije na sajtu su besplatne Unsplash stock fotografije**, ručno provjerene da vizuelno odgovaraju opisu (fotografisao sam thumbnail svake i vizuelno potvrdio sadržaj prije upotrebe — vidi listu izvora niže). Preporuka: zamijeniti stvarnim fotografijama iz lokala/menija čim budu dostupne — to će odmah podići autentičnost i konverziju.
7. **Combo popusti** — Glovo ne prikazuje "staru" i "novu" cijenu za pakete (combo cijena = zbir pojedinačnih cijena, nema realnog popusta u podacima), pa sekcija "Specijalne ponude" prikazuje pakete **bez izmišljene lažne popust cijene** (nisam htio prikazati neistinit "bilo/sada" jer podaci to ne podržavaju). Ako vlasnik uvede stvarni popust, dodati ga u `.special-price` blokove.
8. **Naziv izrađivača sajta** u footeru — placeholder `[Naziv izrade]`, zamijeniti po želji.

---

## 3. Gdje šta ide — vodič kroz `index.html`

Fajl je jedna dugačka HTML datoteka, podijeljena komentarima `<!-- ================= SEKCIJA ================= -->`:

1. **HEADER** (`<header>`) — logo/monogram "SB", navigacija, dugme "Pozovi i naruči" (`tel:`), hamburger meni za mobilni.
2. **HERO** (`#top`) — pozadinska slika, slogan, 2 CTA dugmeta ("Pogledaj meni" + "Pozovi i naruči"), brzi statistički brojevi.
3. **MENI** (`#meni`) — filter tabovi (JS, `data-filter` / `data-cat` atributi) + grid kartica. Svaka kartica = slika, naziv, opis, cijena, opciono `badge best/new`.
4. **SPECIJALNE PONUDE** (`#ponude`) — 5 combo paketa sa Glova.
5. **O NAMA** (`#o-nama`) — tekst i statistika, sastavljeno na osnovu javnih podataka (označeno placeholder komentarom za doradu).
6. **TIM** (`#tim`) — vlasnik (stvaran) + 2 placeholder kartice.
7. **GALERIJA** (`#galerija`) — 5 Unsplash fotografija u grid layoutu, klik otvara veću verziju.
8. **RECENZIJE** (`#recenzije`) — 3 placeholder kartice.
9. **LOKACIJA** (`#lokacija`) — adresa, radno vrijeme (placeholder), Google Maps embed (radi bez API ključa, koristi javni `?output=embed` URL).
10. **KONTAKT** (`#kontakt`) — telefon (`tel:`), email, Instagram. Nema forme niti WhatsApp dugmeta — biznis prima porudžbine isključivo telefonom, pa je sav online-ordering UI namjerno uklonjen (vidi napomenu ispod).
11. **FOOTER** — kratak opis, linkovi, kontakt, radno vrijeme, social ikone (Instagram + telefon), copyright sa automatskom godinom (JS).
12. **Plutajuće dugme za poziv** (`.call-float`) — donji desni ugao, fiksno, `tel:` link, uvijek vidljivo.

**CSS** je u `<style>` u `<head>` (CSS custom properties na vrhu, `:root{--brand:...}` — mijenjaj boje samo tu za rebranding). **JS** je u `<script>` na dnu — filter menija, scroll-reveal animacije (IntersectionObserver), mobilni meni.

> **Napomena o uklonjenom WhatsApp/online-naručivanju:** Prva verzija sajta je uključivala WhatsApp CTA dugmad, plutajuće WhatsApp dugme i formu za brzu porudžbinu koja je slala poruku na WhatsApp. Vlasnik je potvrdio da posao **ne prima porudžbine ni na koji način osim telefonom**, pa je sav taj UI uklonjen i zamijenjen isključivo sa `tel:+38765911271` linkovima (header, hero, plutajuće dugme, kontakt kartica, footer).

---

## 4. Kako ovo prilagoditi za DRUGOG klijenta (reusability napomena)

- Boje: sve su CSS varijable u `:root` (`--brand`, `--accent`, `--ink`, `--bg`...) — promijeni tu, ne po cijelom fajlu.
- Telefonski broj: pretraži `38765911271` (format za `tel:` linkove, bez + i razmaka) i `065 911 271` (prikazani format) i zamijeni svuda.
- Meni stavke: svaka `.menu-card` je samostalan blok — kopiraj/izmijeni/obriši po potrebi, pazi na `data-cat` atribut da odgovara jednom od tabova.
- Fotografije: svi `src="https://images.unsplash.com/..."` linkovi — zamijeniti stvarnim slikama (idealno smještenim lokalno u `/images/` folder radi brzine i nezavisnosti od Unsplasha).

---

## 5. Lista korištenih resursa (sve besplatne, Unsplash)

Sve fotografije su besplatne za komercijalnu upotrebu (Unsplash licenca), ručno vizuelno provjerene prije upotrebe:

- `photo-1550507992-eb63ffee0847` — hero pozadina / baget sendvič
- `photo-1481070555726-e2fe8357725c` — pohovana piletina sendvič (Ljuto pile)
- `photo-1553909489-cd47e0907980` — klasičan sendvič (Ljuto Pile Tortilja)
- `photo-1509722747041-616f39b57569` — baget sendvič sa povrćem (Pileća Tortilja / Posna Tuna Tortilja)
- `photo-1554433607-66b5efe9d304` — sub sendvič na tanjiru (Čvarkov / galerija)
- `photo-1528735602780-2552fd46c7af` — grilovani sendvič (Cezar / Fungi)
- `photo-1567234669003-dce7a7a88821` — sendvič sa čačkalicom (Specijal)
- `photo-1461023058943-07fcbe16d735` — deli sendvič na dasci (Dački / Tuna / Voda)
- `photo-1540189549336-e6e99c3679fe` — miješana salata (Box Salata)
- `photo-1595475207225-428b62bda831` — cezar salata (Cezar Salata)
- `photo-1573080496219-bb080dd4f877` — korpa pomfrita (Pomfrit i parmezan / galerija)
- `photo-1585109649139-366815a0d713` — pomfrit u posudi (Obični pomfrit)
- `photo-1528207776546-365bb710ee93` — palačinke sa bobicama (slatki sendviči — simbolična zamjena)
- `photo-1600271886742-f049cd451bba` — sok od narandže (pića)
- `photo-1517248135467-4c7edcad34c4` — enterijer restorana (O nama / galerija)
- `photo-1554118811-1e0d58224f24` — enterijer kafića (galerija)
- `photo-1600335895229-6e75511892c8` — činije salata odozgo (galerija)
- `photo-1509440159596-0249088772ff` — svjež hljeb (O nama / galerija)

Format URL-a: `https://images.unsplash.com/{photo-id}?w=BROJ&q=75` — Unsplash dozvoljava direktno linkovanje (hotlinking), ali za produkciju je bolje slike preuzeti i servirati lokalno (brže učitavanje, nezavisnost od trećeg servisa).

Google fontovi (CDN, besplatno): **Fraunces** (naslovi) i **Inter** (tekst) — `fonts.googleapis.com`.

Favicon: generisan inline kao SVG monogram "SB" (data URI, nema potrebe za posebnim fajlom) — zamijeniti pravim logom kad bude dostupan.

---

## 6. Tehničke napomene

- Nema frameworka, nema build koraka — samo otvoriti `index.html` u browseru ili prevući na Netlify/Vercel/GitHub Pages.
- Responsive breakpoints na 960px i 760px (tablet/mobilni), fluid tipografija sa `clamp()`.
- SEO: title, meta description, Open Graph tagovi, i JSON-LD `FastFoodRestaurant` strukturisani podaci (Google može prikazati rich snippet).
- Sve animacije su suptilni fade+slide-up efekti pri skrolu (IntersectionObserver), bez teških biblioteka.
- Nema forme niti backend/server logike — svi CTA-ovi su `tel:` linkovi koji direktno pokreću poziv, u skladu sa tim da posao prima porudžbine isključivo telefonom.
