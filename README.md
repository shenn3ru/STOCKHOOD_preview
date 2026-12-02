# Stockhood — demo

Versiune demonstrativă a aplicației Stockhood: fără bază de date, toate datele sunt exemple și se resetează la reîncărcarea paginii. Este un site static (un singur `index.html`), deci se publică pe Vercel gratuit, fără nicio configurare de server.

Se poate instala ca aplicație pe telefon sau calculator (PWA) și pornește și fără internet după prima deschidere.

## Ce e în arhivă

```
public/
  index.html             aplicația
  manifest.webmanifest   numele, culorile și iconițele pentru instalare
  sw.js                  service worker (funcționare offline)
  icons/                 iconițele aplicației
vercel.json              setări Vercel (folderul public, antete de securitate)
package.json             comenzi utile: npm run dev / npm run deploy
```

## Varianta 1 — prin GitHub (recomandat, se actualizează singur)

1. Creează un depozit nou pe https://github.com/new (de exemplu `stockhood-demo`).
2. Încarcă toate fișierele din arhivă (butonul „uploading an existing file”, trage tot conținutul folderului, nu folderul în sine).
3. Intră pe https://vercel.com/new, conectează-te cu GitHub și alege depozitul.
4. La „Framework Preset” lasă **Other**. Nu schimba nimic altceva. Apasă **Deploy**.
5. În ~30 de secunde primești o adresă de forma `stockhood-demo.vercel.app`.

De acum, orice fișier schimbat pe GitHub se publică automat.

## Varianta 2 — din calculator, cu linia de comandă

Ai nevoie de Node.js (https://nodejs.org, versiunea LTS). Dezarhivează arhiva într-un folder numit `stockhood-demo`.

```bash
cd stockhood-demo
npm run dev        # deschide http://localhost:3000 ca să vezi aplicația local
npm run deploy     # prima dată îți cere să te conectezi la Vercel, apoi publică
```

La întrebările Vercel răspunde: proiect nou, numele `stockhood-demo`, iar la „Want to modify these settings?” răspunde **N**.

## Domeniu propriu (opțional)

În Vercel: proiectul → **Settings → Domains** → adaugi de exemplu `demo.stockhood.md` și urmezi instrucțiunile pentru DNS.

## Instalare ca aplicație

- **Android / Chrome:** deschide adresa → meniul ⋮ → „Instalează aplicația”.
- **iPhone / Safari:** butonul Partajare → „Adaugă pe ecranul principal”.
- **Calculator (Chrome / Edge):** iconița de instalare din bara de adrese.

## De știut

- Nu există bază de date și nici conturi: e doar pentru prezentare. Butonul „Repornește demo-ul” readuce datele inițiale.
- Recunoașterea AI din poză, harta și verificarea codurilor sunt simulate.
- Când schimbi `index.html`, mărește numărul din `sw.js` (`stockhood-demo-v1` → `v2`) ca telefoanele care au instalat aplicația să ia versiunea nouă.
