# Frontend Portal Desa Tambakrigadung

Frontend website Portal Desa Tambakrigadung untuk menampilkan informasi desa, berita, UMKM, potensi desa, galeri, APBDes, dan kontak. Aplikasi ini dibuat menggunakan React dan Vite.

> Repository ini berisi aplikasi frontend. Fitur yang membutuhkan data dinamis dan pengelolaan admin memerlukan backend API yang berjalan dan dapat diakses.

## Fitur

### Halaman publik

- Beranda dan informasi desa
- Berita dan halaman detail berita
- Katalog UMKM, detail UMKM, dan formulir pendaftaran UMKM
- Potensi desa
- Galeri dan detail galeri
- Informasi APBDes
- Kontak desa

### Halaman admin

- Login dan dashboard admin
- Pengelolaan berita, UMKM, galeri, potensi, APBDes, kontak, profil/perangkat desa, dan data kependudukan
- Pengelolaan pengaduan melalui halaman admin kontak

Fitur admin berkomunikasi dengan backend API; frontend saja tidak menyediakan penyimpanan atau pemrosesan data tersebut.

## Teknologi

- React 18
- Vite 5
- React Router
- Lucide React

## Menjalankan secara lokal

Pastikan Node.js dan npm sudah terpasang.

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite di terminal.

Untuk membuat dan melihat build produksi secara lokal:

```bash
npm run build
npm run preview
```

## Konfigurasi API

Buat file `.env` di folder aplikasi frontend bila perlu mengganti URL API:

```env
VITE_API_URL=https://alamat-backend-kamu/api
VITE_USE_MOCK=false
```

- `VITE_API_URL` adalah alamat dasar backend API. Jika tidak diatur, aplikasi menggunakan `http://localhost:5000/api`.
- `VITE_USE_MOCK=true` mengaktifkan data mock untuk pratinjau sejumlah konten publik tanpa API. Fitur admin tetap membutuhkan backend.
- Untuk deployment, atur variabel tersebut di pengaturan environment platform hosting dan jalankan ulang proses build.
- Jangan menaruh password, token rahasia, atau kredensial privat di variabel `VITE_*`; nilainya dapat terlihat oleh pengguna browser.

Jangan commit `.env` yang berisi konfigurasi lokal atau rahasia. Jika diperlukan, bagikan nama variabel dan contoh nilai tanpa rahasia melalui `.env.example`.

## Struktur folder

```text
.
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── public/                 # Gambar dan aset publik
└── src/
    ├── components/         # Komponen halaman dan layout
    ├── context/            # React context
    ├── data/               # Data mock dan konfigurasi
    ├── hooks/
    ├── pages/              # Halaman publik dan admin
    ├── services/           # Komunikasi dengan backend API
    ├── styles/
    └── utils/
```

## Rute

### Publik

| Rute | Halaman |
|---|---|
| `/` | Beranda |
| `/apbd` | Informasi APBDes |
| `/potensi` | Potensi desa |
| `/umkm` | Daftar UMKM |
| `/umkm/daftar` | Pendaftaran UMKM |
| `/umkm/:slug` | Detail UMKM |
| `/galeri` | Galeri |
| `/galeri/:slug` | Detail galeri |
| `/berita` | Daftar berita |
| `/berita/:slug` | Detail berita |
| `/kontak` | Kontak desa |

### Admin

Halaman admin menggunakan awalan `/admin`, antara lain `/admin/login`, `/admin/dashboard`, `/admin/berita`, `/admin/umkm`, `/admin/galeri`, `/admin/apbd`, `/admin/potensi`, `/admin/kontak`, `/admin/profil`, dan `/admin/kependudukan`. Halaman admin selain login memerlukan autentikasi dan backend.

## Deployment

Atur root/build directory hosting ke folder yang berisi `package.json` frontend. Gunakan perintah build `npm run build`; hasil build berada di `dist/`.

Aplikasi memakai React Router. Hosting perlu mengarahkan rute yang tidak cocok dengan file statis kembali ke `index.html` agar tautan langsung ke halaman seperti `/berita/contoh` tetap berfungsi. File `public/_redirects` menyediakan aturan fallback untuk platform yang mendukung format tersebut; platform lain mungkin memerlukan aturan rewrite yang setara.

Pastikan `VITE_API_URL` mengarah ke backend yang sudah di-deploy jika ingin menggunakan data langsung dan fitur admin.
