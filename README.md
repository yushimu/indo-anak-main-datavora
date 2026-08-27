# Petualangan Bahasa Indonesia Ceria 🎈

Game edukasi Bahasa Indonesia untuk anak — kini sebuah **platform**: main sendiri,
main bareng (live quiz), progres pemain, PWA, dan panel admin white-label + kelola
konten. Jalan **tanpa backend** (mode lokal) dan otomatis naik ke **mode server**
saat Redis (Vercel KV / Upstash) diaktifkan.

## 📘 Panduan

| Panduan | Untuk siapa |
|---|---|
| **[PANDUAN-MAIN.md](PANDUAN-MAIN.md)** | Anak, orang tua, guru — cara main, bintang, badge, room, Live |
| **[PANDUAN-INSTALL.md](PANDUAN-INSTALL.md)** | Admin — pasang di Vercel dari nol, 4 tahap, + mengatasi masalah |

## Fitur

**Untuk pemain**
- **Penyiapan bertahap (4 langkah)**: **Nama → Room → Level → Fokus → main**, dengan
  indikator langkah di atas (bisa diklik untuk mundur), tombol *Kembali*/*Lanjut*, dan
  ringkasan pilihan sebelum mulai. Muncul saat pertama kali main atau lewat *Ganti
  pemain*; pemain lama langsung ke menu.
- **Menu utama langsung ke game**: room, level, dan fokus tidak lagi memakan layar —
  cukup satu bar ringkas berisi chip *Room · Level · Fokus*, tombol **🎮 Main bareng
  (Live)**, dan tombol **⚙️ Ubah** yang membuka kembali penyiapan di langkah Room.
- **13 mini-game**: Tebak Huruf, Lawan Kata, Persamaan Kata, Tebak Warna, Mana yang
  Beda?, Dengar & Pilih (suara TTS), Susun Suku Kata, Susun Kalimat, Tanda Baca,
  Kata Depan (di/ke/dari), **Kata Baku** (ejaan KBBI: *apotek* atau *apotik*?), Baca
  & Jawab, dan Ayo Berhitung.
- **Bank ≥30 soal per game** (total ±355 soal; "Ayo Berhitung" digenerate acak tanpa
  batas). Satu sesi main mengambil **8 soal acak** dari bank, jadi tiap main ulang
  terasa baru. Ingin sesi lebih panjang? Ubah satu konstanta `ROUNDS` di
  `index.html` (mis. `const ROUNDS=30;`).
- **3 Level** (Pemula/Menengah/Mahir) & **7 Fokus** (Semua, Kosakata, Kalimat, Tata
  Bahasa, Membaca, Menyimak, Berhitung).

> **Ukuran bank & level.** Level menyaring bank berdasarkan panjang kata (Pemula 0–6
> huruf, Menengah 5–8, Mahir 7+) lewat `bandFilter`. Bila hasil saringan **kurang dari
> `ROUNDS`**, fungsi itu diam-diam mundur ke seluruh bank — levelnya jadi tak terasa.
> Karena itu bank `huruf` (44) dan `suku` (41) sengaja lebih besar dari 30: tiap level
> harus punya ≥8 soal *sendiri*. Kalau menambah/mengurangi soal lewat panel admin,
> jaga agar tiap rentang panjang tetap terisi.
- **Progres pemain**: XP & level pemain, **runtun harian (streak)**, **9 badge**,
  **riwayat main** — semua di modal **👤 Profil**.
- **Room & papan bintang** per room (kode + link `?room=...&level=...`).
- **🎮 Main bareng (Live)** — kuis serentak: host membuat kuis, semua pemain
  menjawab soal yang **sama pada waktu yang sama**, skor live + bel cepat (poin
  bonus makin cepat menjawab). *(butuh mode server)*
- **PWA**: bisa di-*install* ke layar utama & main **offline** (shell dicache).
- **Interaktif & animasi**: efek suara (Web Audio, tanpa file — tombol 🔊 di header
  untuk mute), animasi kartu & tombol, percikan bintang saat benar, maskot yang
  bereaksi, hitung bintang beranimasi, **combo** (bonus untuk jawaban benar
  beruntun), dan transisi antar layar. Semua otomatis nonaktif bila perangkat
  memilih *reduce motion*.
- **Suara ucap native Indonesia (Gemini TTS)**: game "Dengar & Pilih" dan tombol
  🔊 Dengar (di Tebak Huruf, Lawan Kata, Persamaan Kata) memakai suara natural
  Bahasa Indonesia dari **Gemini TTS**. Aktif bila `GEMINI_API_KEY` diset; jika
  tidak, otomatis **fallback ke suara TTS bawaan browser** (`id-ID`). Audio
  di-cache di sisi klien (per sesi) dan di **Vercel KV** (lintas pengguna) agar
  hemat biaya & cepat.

**Untuk admin** — **halaman terpisah `admin.html`** (tautan ⚙️ Admin di footer, atau
buka `/admin` langsung)
- **Merek (white-label)**: nama, warna aksen, maskot, logo, sub-judul, footer,
  ganti password — dengan **pratinjau langsung** yang meniru header game, berubah
  saat mengetik sebelum disimpan. White-label ikut mewarnai halaman admin sendiri.
- **Kelola konten soal**: edit/tambah/hapus soal tiap game (editor JSON dengan
  **validasi hidup** — memberi tahu JSON rusak & jumlah soal saat mengetik).
  Simpan **lokal** (perangkat ini) atau **ke server** (berlaku untuk semua pemain).
- **Dashboard**: total game dimainkan & jumlah pemain unik *(butuh mode server + kunci admin)*.
- **Status server**: menampilkan Redis / `ADMIN_KEY` / Gemini TTS aktif atau tidak,
  supaya jelas kenapa sebuah tombol nonaktif.

## Peran (Role)

| Peran | Masuk | Kemampuan |
|-------|-------|-----------|
| **User** | `index.html` — isi nama | Main solo & live, progres, room |
| **Admin** | `admin.html` (`/admin`) + password (`admin123` bawaan — ganti!) | White-label, kelola konten, dashboard |

Password admin diverifikasi di sisi klien (praktis, bukan pengaman server). Aksi
yang menulis ke server (simpan konten global, dashboard) diamankan terpisah oleh
**`ADMIN_KEY`** (lihat bawah) — kunci ini tidak ada di kode; admin mengetiknya di
panel dan dikirim lewat header `x-admin-key`.

> **Memisahkan admin ke halaman sendiri tidak menambah keamanan.** `admin.html`
> tetap bisa dibuka siapa pun, dan passwordnya tetap diperiksa di browser — sama
> seperti sebelumnya saat masih berupa panel di dalam `index.html`. Yang berubah
> hanya kerapian: game tidak lagi memuat kode admin. Satu-satunya pengaman nyata
> tetap `ADMIN_KEY` di sisi server. Halaman admin diberi `noindex,nofollow` agar
> tidak muncul di mesin pencari — itu menghindari penemuan tak sengaja, bukan
> pengaman.

## Arsitektur file

Sejak admin dipisah, ada kode yang dipakai bersama dua halaman:

| File | Isi | Dipakai |
|---|---|---|
| `shared.js` | kunci localStorage, merek (`CFG`, `applyBranding`), **bank soal**, `applyContent`/`currentContent`, `detectCaps` | `index.html` + `admin.html` |
| `app.css` | token warna `:root`, appbar, panel, btn, field, tabbar | `index.html` + `admin.html` |
| `index.html` | mesin game, wizard, live, profil (+ CSS khusus game) | — |
| `admin.html` | gerbang login, 3 tab, pratinjau white-label | — |

**Aturan penting:**
- `shared.js` adalah **script klasik, bukan ES module** — supaya `index.html` tetap
  bisa dibuka lewat `file://` untuk pengembangan cepat (modul ditolak CORS di `file://`).
  Ia harus dimuat **sebelum** `<script>` inline tiap halaman.
- Jangan mendeklarasikan ulang nama yang sudah ada di `shared.js` (`$`, `esc`,
  `showFeedback`, `ONLINE`, `CFG`, bank soal, …). Deklarasi ganda di dua script
  klasik = **SyntaxError** dan seluruh halaman mati.
- Bank soal **hanya** boleh hidup di `shared.js`. Kalau diduplikat, soal yang diedit
  admin akan menyimpang dari yang dipakai game.

## Mode Lokal vs Server

| | Mode lokal (default) | Mode server (Vercel KV) |
|--|--|--|
| Backend | Tidak perlu | Vercel KV (Redis) |
| Progres, XP, badge | localStorage per perangkat | localStorage per perangkat |
| Papan bintang | Per perangkat | **Lintas perangkat, sinkron** |
| Live quiz | ❌ (butuh server) | ✅ |
| Konten admin | Lokal per perangkat | ✅ global untuk semua |
| Dashboard | ❌ | ✅ (butuh `ADMIN_KEY`) |

App mendeteksi mode otomatis via `GET /api/health`.

> **Batas "real-time":** Live quiz memakai **timeline deterministik** + polling
> (~1.3 dtk). Semua klien menghitung soal aktif dari waktu mulai, jadi soal
> tersinkron tanpa perlu koneksi persisten. Ini bukan WebSocket; untuk latensi
> lebih rendah bisa ditambah Ably/Pusher/Supabase Realtime nanti.

## Deploy ke Vercel

### 1. Deploy (mode lokal langsung jalan)
```bash
npm i -g vercel
cd bhs-indo
vercel --prod
```
Atau import repo di dashboard Vercel (Framework Preset: **Other**, tanpa build).

### 2. Aktifkan mode server (papan bintang lintas perangkat + Live quiz)
1. Vercel → project → **Storage** → **Create Database** → **KV** → **Connect**.
   Vercel menambah env `KV_REST_API_URL` & `KV_REST_API_TOKEN` otomatis.
2. **Redeploy**.

### 3. (Opsional) Suara native Indonesia dari Gemini
1. Buat API key di **Google AI Studio** (Gemini API).
2. Vercel → project → **Settings → Environment Variables** → tambah:
   - **`GEMINI_API_KEY`** = API key kamu (wajib untuk fitur ini)
   - **`GEMINI_VOICE`** = *(opsional)* nama suara, mis. `Kore`, `Aoede`, `Puck`, `Leda`
   - **`GEMINI_TTS_MODEL`** = *(opsional)* default `gemini-2.5-flash-preview-tts`
3. **Redeploy**. Endpoint `/api/tts` akan mengubah teks → suara Bahasa Indonesia.
   Admin juga bisa memilih suara per perangkat di ⚙️ Admin → tab Merek → *Suara Gemini*.

> Key **hanya** dibaca di serverless function (`/api/tts`) — tidak pernah dikirim
> ke browser. Untuk cache lintas pengguna, aktifkan KV (langkah 2). Biaya TTS
> ditekan oleh cache: tiap kata unik hanya sekali panggil ke Gemini.

### 4. (Opsional) Konten global + dashboard
1. Vercel → project → **Settings → Environment Variables** → tambah
   **`ADMIN_KEY`** = kunci rahasia pilihanmu → **Redeploy**.
2. Di app: ⚙️ Admin → tab **Merek** → isi **"Kunci server admin"** dengan nilai
   `ADMIN_KEY` yang sama → **Simpan**. Sekarang tombol *Simpan ke server* & Dashboard aktif.

## Struktur
```
bhs-indo/
├── PANDUAN-MAIN.md     # panduan bermain (anak/guru)
├── PANDUAN-INSTALL.md  # panduan pasang di Vercel (admin)
├── index.html          # game (solo, live, profil) + CSS/JS khusus game
├── admin.html          # panel admin — halaman terpisah, ikut white-label
├── shared.js           # dipakai BERSAMA: merek, bank soal, deteksi server
├── app.css             # dipakai BERSAMA: token warna + komponen dasar
├── manifest.json       # PWA manifest
├── icon.svg            # ikon PWA
├── sw.js               # service worker (offline shell)
├── api/
│   ├── _lib.js         # helper KV, rate-limit, auth, stats (bukan route)
│   ├── health.js       # GET  status server
│   ├── leaderboard.js  # GET  papan bintang room
│   ├── score.js        # POST kirim skor
│   ├── live.js         # GET/POST state live quiz
│   ├── content.js      # GET publik / POST admin: konten global
│   ├── stats.js        # GET admin: dashboard
│   └── tts.js          # GET suara Gemini (native ID) -> WAV, cache KV
├── vercel.json         # header keamanan + cleanUrls
├── package.json        # type:module (ESM), node>=18
└── Game_Bahasa_Indonesia_Ceria.html   # versi asli (arsip)
```

## Keandalan & keamanan
- Input API disanitasi & di-*clamp*; body dibatasi ukurannya.
- **Rate limit** per-IP (via KV) untuk skor, leaderboard, live, konten, stats.
- Skor live dihitung **di server** (anti-curang dari sisi klien); jawaban benar
  dikunci atomik (`HSETNX`/`HINCRBY`) sehingga aman dari balapan antar pemain.
- Service worker tidak pernah men-*cache* `/api/*`.

## Yang belum diuji
Fungsi API **belum diuji terhadap Vercel KV hidup** (Redis tak tersedia di mesin
pengembangan). Logika & sintaks sudah divalidasi; frontend (solo, profil, level,
generator live, editor konten) sudah diuji render di browser headless. Setelah KV
tersambung & redeploy, uji: buat room live di 2 tab, kirim skor, simpan konten
global, buka dashboard.

## Pengembangan lokal
- Cepat: buka `index.html` (mode lokal; API 404 → fallback aman, SW nonaktif di file://).
- Dengan API/KV: `vercel dev` + env `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `ADMIN_KEY`.
