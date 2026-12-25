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
- **Dukungan media** — hasil berupa gambar, video (MP4), atau audio dapat diputar dan diunduh langsung dari halaman hasil.
- **Uploader** drag & drop (gambar/audio, maks. 100 MB).
- **API Key opsional** — klik ikon kunci di header untuk menyimpan API Key Nexa di `localStorage`; dipakai otomatis oleh tool yang membutuhkannya.
- Status API otomatis (aktif/offline) di header.
- Animasi mikro, skeleton loading, dan toast notification.
- Menghormati `prefers-reduced-motion`.

## Daftar Tools

Total **131 tool** dalam 11 kategori:

| Kategori | Tool |
| --- | --- |
| Generator | Fake FF Duo, Fake FF Solo, WMP 1, WMP 2, Nokia, IQC, IQC Dark, TTQC, QC WhatsApp, Instagram Story, Fake Call, To QR |
| Downloader | AIO Downloader, TikTok, Instagram, CapCut, Spotify, Apple Music, MediaFire, Pinterest, Quran Audio, SoundCloud, Facebook, Instagram (Semua), Instagram Stories, YouTube Audio (Cari), YouTube Video (Cari), YouTube MP4, Spotify Cari, Spotify Playlist, YouTube Playlist |
| AI | ChatGPT Pro, GPT-4, Felo AI, Meta Llama, DeepSeek AI, Character AI, Img to Prompt, Suno AI Music\*, Suno Task Status\*, Text2Music\*, Text2Music Get\*, DeepSeek V4 Flash\* |
| Canvas | Brat, Brat Video, Brat Video 2, Fake FF Squad, Fake FF Quintet, Fake FF Old, Fake ML, Drake Meme, TTP (Text to PNG), Smeme, Foto to ASCII, MP4 to ASCII, Music Card |
| Anime | Animasu (Search, Detail, Stream, Ongoing, Completed, Populer, Jadwal), Animekuindo (Search, Detail, Stream, Terbaru, Tamat), Komiku (Home, Terbaru, Detail, Search, Chapter), Komikindo Search |
| Search | MCPDL Search, YouTube Search, Lyric Search, Lyric Detail, Lahelu Search, Sound Effect, Sound Effect Detail, Detik Search, Stickerly Detail |
| Tools | Stalker FF, AM Preset, Wink HD, NGL, Remove Background, RemoveBG v2, HD Gambar, Autotrace, PNG to JPG, MP4 to Foto Live, Upscale, Upscale v1, Remini, Screenshot Phone/Tablet/Desktop, Stalker ML (Publik), Stalker PUBG, Roblox Stalker, TikTok Stalker, Instagram Stalker, Twitter Stalker, GitHub Stalker, SuperSus Stalker, Cek Clan CoC, Chords Search, Chords Detail, Pemain eFootball, Build ML\*, Stalker ML\*, Netflix Token\*, Netflix Region\*, Cari Preset CapCut\*, Uploader |
| Info | Info Gempa BMKG, Info Cuaca, Metadata Channel WA, Detik News |
| Islami | Doa Harian, Al-Quran Surah, Sholat: Provinsi, Sholat: Kab/Kota, Sholat: Jadwal Bulanan |
| Random | Random PAP, Random Anime, Quote Bucin |
| Berita | FF News, Kompas News |

\* Membutuhkan API Key Nexa (atur lewat ikon kunci di header).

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
- `P` — parser respons JSON per tool (`P.media`, `P.list`, `P.anime`, `P.news`, `P.gen`, dll.).
- `T` — definisi/daftar tools (`id`, kategori, endpoint, field input, parser, `key`).
- `getKey()` / `KEYL` — baca/simpan API Key Nexa di `localStorage`.
- `run()` — eksekusi request tool (termasuk penanganan API Key dan respons biner).
- `show()` / `showImg()` / `showMedia()` — render hasil JSON, gambar, serta video/audio.
- `route()` — router berbasis hash.

### Menambah tool baru

Tambahkan entri ke array `T`. Bila respons perlu diolah, tambahkan parser di objek `P`, lalu rujuk lewat `parse: P.namamu`.

```js
{id:'contoh',c:'Tools',n:'Nama Tool',i:'sparkles',p:'/api/contoh',kind:'json',
 parse:j=>({title:'Hasil', info:[['Kunci', j.data]]}),
 f:[{k:'url',l:'Link',t:'link',ph:'https://...'}]}
```

- `kind`: `img` (respons gambar), `blob` (respons gambar/video/audio biner), atau `json` (respons JSON).
- `f[].t`: `img` (input gambar + tombol upload), `link` (tombol tempel), `sel` (select).
- `x`: parameter query tetap, mis. `x:{device:'phone'}`.
- `key:1`: tool memerlukan API Key Nexa (diambil otomatis dari `getKey()`).

## Catatan

- Sebagian fitur bergantung pada API pihak ketiga; jika API berubah/down, tool terkait bisa gagal.
- Endpoint uploader harus mengirim header CORS agar upload langsung berhasil dari browser.
- API Key disimpan di `localStorage` browser dan dikirim sebagai parameter `key` (hanya untuk tool bertanda `*`). Ini kredensial pribadi — jangan dibagikan.
- Aplikasi berjalan sepenuhnya di sisi klien; tidak ada backend di repo ini.
- Label antarmuka menggunakan Bahasa Indonesia.
