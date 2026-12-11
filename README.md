# Kas iš mūsų? – BNI vakarėlio žaidimas

Žaidimas telefonu iki ~15 (ir daugiau) žaidėjų. Kiekvienas balsuoja savo telefone, vedėjas valdo raundus.
Telefonai sujungiami per nemokamą **Google Firebase Realtime Database**, o puslapis talpinamas **GitHub Pages**.

## Failai

| Failas | Kas tai |
|---|---|
| `index.html` | Visas žaidimas (dizainas, klausimai, logika) |
| `config.js` | Jūsų Firebase nustatymai – juos reikia įrašyti |
| `database.rules.json` | Duomenų bazės taisyklės (įklijuojamos Firebase konsolėje) |

## 1. Sukurkite Firebase duomenų bazę (~5 min., nemokamai)

1. Eikite į <https://console.firebase.google.com> ir prisijunkite su Google paskyra.
2. **Add project / Sukurti projektą** → pavadinkite, pvz., `bni-zaidimas` → Google Analytics galite išjungti.
3. Kairėje: **Build → Realtime Database → Create database** → vieta **Belgium (europe-west1)** → **Start in locked mode**.
4. Skirtuke **Rules** ištrinkite viską, įklijuokite failo `database.rules.json` turinį ir spauskite **Publish**.

## 2. Gaukite nustatymus

1. Projekto pradžios puslapyje paspauskite **</>** (Web) ikoną → įrašykite bet kokį pavadinimą → **Register app**.
2. Bus parodytas kodas su `const firebaseConfig = { ... }`.

## 3. Įrašykite nustatymus į `config.js`

Nukopijuokite reikšmes (`apiKey`, `authDomain`, `databaseURL`, `projectId`, `appId`) į `config.js`.
Jei `databaseURL` kode nerodomas – jį rasite **Realtime Database** puslapio viršuje (prasideda `https://…firebasedatabase.app`).

> Šie raktai nėra slapti – Firebase juos skirtas naudoti viešose svetainėse. Prieigą riboja taisyklės iš 1 žingsnio.

## 4. Įkelkite į GitHub

1. <https://github.com/new> → pavadinimas, pvz., `bni-zaidimas` → **Public** → **Create repository**.
2. **Add file → Upload files** → įmeskite `index.html`, `config.js`, `README.md`, `database.rules.json` → **Commit changes**.
3. **Settings → Pages** → *Source*: **Deploy from a branch** → *Branch*: `main`, `/ (root)` → **Save**.
4. Po 1–2 min. žaidimas bus adresu `https://JUSU-VARDAS.github.io/bni-zaidimas/`.

## Kaip žaisti vakarėlyje

1. Vedėjas atsidaro nuorodą, pasirenka vardą ir spaudžia **„Sukurti naują žaidimą“**.
2. Ekrane atsiranda 4 simbolių kodas ir nuoroda – jas parodykite / išsiųskite visiems (pvz., per WhatsApp).
3. Žaidėjai atsidaro nuorodą (kodas įsirašo pats), pasirenka vardą ir spaudžia **„Prisijungti“**.
4. Vedėjas pasirenka žaidimo tipą (mišrus, tik balsavimai, visa Kalėdų viktorina arba vienas jos raundas), raundų skaičių ir spaudžia **„Pradėti“**.

Jei vedėjo telefonas atsijungia – kitas žaidėjas gali paspausti **„Perimti vedėjo vaidmenį“**, taškai išlieka.

## Klausimų redagavimas

Visi klausimai yra `index.html` failo pradžioje, `<script>` dalyje:

- `M` – narių vardai ir įmonės (iš jų automatiškai kuriama viktorina „Ar pažįsti savo klubą?“)
- `V` – „Kas iš mūsų greičiausiai …?“ (rašoma tik klausimo pabaiga)
- `F` – pilni balsavimo klausimai
- `R` – „Kam iš mūsų pirmam perduotum rekomendaciją, jei …?“
- `X` – Kalėdų viktorina (500 klausimų iš failo „BNI Atlantas Kalėdų viktorina“): `[raundas 1–6, tipas, klausimas, atsakymas, [variantai]]`; tipas `v` – su variantais, `k` – atspėk narį, `a` – atviras klausimas
- `T` – BNI viktorina: `["klausimas", "teisingas atsakymas", "klaidingas", "klaidingas", "klaidingas"]`

GitHub'e failą galima redaguoti tiesiai naršyklėje (pieštuko ikona) – pakeitimai pasirodo po ~1 min.

## Nemokamo plano ribos

Firebase nemokamas planas (Spark) leidžia 100 vienu metu prisijungusių ir 1 GB duomenų – vakarėliui to daugiau nei pakanka.
