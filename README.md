# Tiyoy Tools

Kumpulan alat serba-serbi (all-in-one) dalam satu file HTML. Antarmuka ringan, responsif, mendukung mode terang/gelap, dan siap dijalankan langsung di browser tanpa build step.

Dibuat oleh **TiyoyDev**.

## Fitur

- **Single file** — seluruh HTML, CSS, dan JavaScript berada di `index.html`.
- **Tanpa dependency lokal** — ikon SVG inline (custom), font dari Google Fonts.
- **Tema terang/gelap** dengan penyimpanan preferensi di `localStorage`.
- **Pencarian & kategori** tools di halaman beranda.
- **Hash router** (`#/tool-id`) sehingga halaman tool bisa di-bookmark/refresh.
- **Smart networking / anti-CORS** — mencoba direct request lalu beberapa proxy publik (`corsproxy.io`, `allorigins`, `codetabs`, `thingproxy`, `cors.eu.org`) dengan timeout total 2 menit per request.
- **Unduh hasil** dengan konversi ke blob terlebih dahulu (fallback buka tab baru bila gagal).
- **Uploader** drag & drop (gambar/audio, maks. 100 MB).
- Status API otomatis (aktif/offline) di header.
- Animasi mikro, skeleton loading, dan toast notification.
- Menghormati `prefers-reduced-motion`.

## Daftar Tools

| Kategori | Tool |
| --- | --- |
| Generator | Fake FF Duo, Fake FF Solo, WMP 1, WMP 2, Nokia, IQC, IQC Dark, TTQC, QC WhatsApp, Instagram Story, Fake Call, To QR |
| Downloader | TikTok, Instagram, CapCut, Spotify, Apple Music, MediaFire, Pinterest, Quran Audio |
| AI | ChatGPT Pro |
| Tools | Stalker FF, AM Preset, Wink HD, NGL, Uploader |

## Teknologi

- HTML5 + CSS3 (custom properties, `color-mix`, grid/flex)
- Vanilla JavaScript (ES2017+, tanpa framework/bundler)
- [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), [Amiri](https://fonts.google.com/specimen/Amiri) (Google Fonts)
- Ikon SVG inline

## Menjalankan

Cukup buka `index.html` di browser modern:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Atau jalankan static server lokal agar perilaku sama seperti produksi:

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Lalu akses `http://localhost:8080`.

## Konfigurasi

Semua konfigurasi ada di bagian atas `<script>` pada `index.html`:

```js
const API  = 'https://api.nexadev.my.id';      // base URL API
const UP   = 'https://clooud.my.id/uploder/';   // endpoint uploader
const DOCS = API;                               // tautan tombol "API"
const TIMEOUT = 120000;                         // timeout per request (ms)
const PROXY = '';                               // URL Cloudflare Worker opsional, mis. 'https://nexa-proxy.akun.workers.dev/?url='
```

**Tentang proxy:** isi `PROXY` dengan worker milik Anda sendiri untuk jalur tercepat/terpercaya. Jika kosong, aplikasi tetap memakai daftar proxy publik cadangan. Beberapa endpoint pihak ketiga dapat memblokir proxy publik; untuk hasil terbaik gunakan worker sendiri.

## Struktur Proyek

```
Tools-AllInOne/
└── index.html   # Seluruh aplikasi (UI, style, logika, daftar tools)
```

### Bagian penting di `index.html`

- `ICN` — kumpulan path ikon SVG.
- `P` — parser respons JSON per tool.
- `T` — definisi/daftar tools (`id`, kategori, endpoint, field input, parser).
- `run()` — eksekusi request tool.
- `show()` / `showImg()` — render hasil.
- `route()` — router berbasis hash.

### Menambah tool baru

Tambahkan entri ke array `T` (sekitar baris 447). Bila respons perlu diolah, tambahkan parser di objek `P`, lalu rujuk lewat `parse: P.namamu`.

```js
{id:'contoh',c:'Tools',n:'Nama Tool',i:'sparkles',p:'/api/contoh',kind:'json',
 parse:j=>({title:'Hasil', info:[['Kunci', j.data]]}),
 f:[{k:'url',l:'Link',t:'link',ph:'https://...'}]}
```

- `kind`: `img` (respons gambar) atau `json` (respons JSON).
- `f[].t`: `img` (input gambar + tombol upload), `link` (tombol tempel), `sel` (select).

## Catatan

- Sebagian fitur bergantung pada API pihak ketiga; jika API berubah/down, tool terkait bisa gagal.
- Endpoint uploader harus mengirim header CORS agar upload langsung berhasil dari browser.
- Aplikasi berjalan sepenuhnya di sisi klien; tidak ada backend di repo ini.
- Label antarmuka menggunakan Bahasa Indonesia.
