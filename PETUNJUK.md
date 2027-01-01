# Petunjuk Website Ulang Tahun

Website ini terdiri dari satu file `index.html` plus folder `assets/`. Semua data pribadi
(nama, PIN, tanggal lahir, foto, surat, lagu) ada di **satu blok** bernama `CONFIG` di dalam
`index.html`. Buka file itu dengan teks editor (Notepad, VS Code, TextEdit), cari tulisan
`const CONFIG = {`, lalu ubah isinya.

## 1. Ganti nama, PIN, tanggal lahir, dan pengirim

```js
const CONFIG = {
  name: 'Alya',                          // nama yang berulang tahun
  pin: '1234',                           // kode rahasia (angka). Isi null kalau tidak mau pakai PIN
  birthday: { month: 5, day: 20 },       // tanggal lahir (bulan 1-12)
  sender: 'Dariku',                      // nama kamu (tanda tangan surat & footer)
  ...
```

| Yang mau diubah      | Baris di CONFIG  | Contoh                        |
|-----------------------|------------------|-------------------------------|
| Nama dia              | `name`           | `'Nabila'`                    |
| Kode PIN              | `pin`            | `'1402'` atau `null`          |
| Tanggal lahir         | `birthday`       | `{ month: 2, day: 14 }`       |
| Nama kamu             | `sender`         | `'Raka'`                      |
| Teks setelah PIN benar| `revealText`     | `'Untuk Nabila…'`             |

PIN boleh lebih dari 4 digit, kotak isinya otomatis menyesuaikan.

## 2. Ganti foto galeri

Cara paling gampang: **timpa file di `assets/images/`** dengan foto kamu sendiri, pakai nama
yang sama: `img1.jpg`, `img2.jpg`, `img3.jpg`, `img4.jpg`, `img5.jpg`. Tidak perlu ubah kode.

- Disarankan foto **portrait** (tegak), rasio 3:4 paling pas. Kalau landscape pun tetap bisa, fotonya dipotong tengah.
- Supaya website ringan, kecilkan dulu foto ke lebar ±900 px.
- Mau lebih dari 5 foto? Tambahkan baris baru di `photos`:
  ```js
  photos: [
    { src: 'assets/images/img1.jpg', caption: 'tulisan kecil di bawah foto' },
    { src: 'assets/images/img6.jpg', caption: 'foto tambahan' },
  ],
  ```
  `caption` adalah tulisan miring kecil di bawah foto.

## 3. Ganti isi surat dan alasan

- `reasons` — daftar "alasan". Satu item = satu catatan (`title` judul, `text` isinya).
  Jumlahnya bebas, tambah atau kurangi sesukanya.
- `letter` — isi surat. Satu item = satu paragraf. Bungkus kata dengan `*bintang*` untuk
  membuatnya pink & miring, contoh: `'*kamu selalu punya tempat untuk pulang.*'`
- `letterSignoff` — kalimat penutup di atas tanda tangan (misal: `'Dengan seluruh cintaku'`).

## 4. Pasang lagu

1. Siapkan file lagu format **MP3**, beri nama `song.mp3`.
2. Letakkan di `assets/audio/song.mp3`.
3. Di `index.html`, ubah bagian `song`:
   ```js
   song: {
     file: 'assets/audio/song.mp3',
     title: 'Judul Lagu',
     artist: 'Nama Penyanyi',
   },
   ```

Kalau `file` dibiarkan kosong (atau file lagunya tidak ditemukan), website otomatis memainkan
melodi "Selamat Ulang Tahun" versi kotak musik sebagai mode demo, jadi pemusatnya tetap berfungsi.

Musik mulai otomatis begitu kode PIN dimasukkan dengan benar (atau saat pertama kali layar
disentuh jika PIN dimatikan).

## 5. Ganti warna (opsional)

Semua warna ada di bagian atas `index.html`, di `:root{ ... }`:
`--bg-deep` (latar), `--rose` / `--rose-soft` / `--rose-bright` (pink), `--gold` (emas),
`--ivory` (teks). Kelopak yang jatuh ikut berubah mengikuti warna ini.

## 6. Cara melihat & membagikan

**Coba di komputer:** klik dua kali `index.html` — website langsung terbuka di browser.
Tidak perlu internet, kecuali untuk memuat huruf (kalau offline, otomatis pakai huruf default).

**Bagikan ke dia (online):** upload seluruh isi folder ini (jangan hanya `index.html`-nya) ke
hosting gratis. Misalnya **Cloudflare Pages**: buka dashboard → *Create project* → *Direct Upload*
→ seret folder ini → selesai, dapat link yang bisa dikirim ke dia.
Netlify Drop dan Vercel juga bisa dengan cara serupa (seret-lepas).

Saat membagikan, kirim juga kode PIN-nya. 😊

## Struktur folder

```
website-ulang-tahun/
├── index.html            ← website + pengaturan (CONFIG)
├── PETUNJUK.md           ← file ini
└── assets/
    ├── images/           ← foto galeri (img1.jpg … img5.jpg)
    └── audio/            ← letakkan song.mp3 di sini
```
