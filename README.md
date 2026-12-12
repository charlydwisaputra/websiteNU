# Website NU Ranting Kalisari

Website resmi dan Sistem Informasi Manajemen (SIM) **Pengurus Ranting Nahdlatul Ulama (PRNU) Kalisari**, Cilongok. Menampilkan profil organisasi, warta kegiatan, galeri, dan ekosistem badan otonom (banom), dilengkapi panel admin untuk mengelola konten dan data keanggotaan.

**Demo:** [website-nu-iota.vercel.app](https://website-nu-iota.vercel.app)

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

<!-- Ganti dengan tangkapan layar asli, simpan di docs/screenshots/ -->
<!-- ![Beranda](docs/screenshots/beranda.png) -->

## Fitur

**Halaman publik**
- **Beranda** dengan banner video (hero) dan ringkasan organisasi
- **Tentang**: sejarah, visi, misi, kegiatan rutin, susunan pengurus, dan peta lokasi (Leaflet)
- **Ekosistem**: profil badan otonom NU (Muslimat NU, Fatayat NU, GP Ansor, IPNU, IPPNU, PMII)
- **Warta**: berita dan kabar kegiatan
- **Galeri**: dokumentasi kegiatan

**Panel admin**
- Manajemen data anggota dan pengurus, termasuk kartu tanda anggota (KTA)
- Manajemen warta, galeri, dan logo banom
- Pengaturan situs, termasuk penggantian video dan poster hero tanpa mengubah kode

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | [Laravel](https://laravel.com) (PHP) |
| Frontend | Blade, [Tailwind CSS](https://tailwindcss.com), [Vite](https://vitejs.dev) |
| Peta | [Leaflet](https://leafletjs.com) |
| Pengujian | PHPUnit |
| Deployment | [Vercel](https://vercel.com) |

## Prasyarat

- PHP dan Composer (versi minimal sesuai `composer.json`)
- Node.js dan npm
- Database yang didukung Laravel (MySQL, PostgreSQL, atau SQLite)

## Instalasi

```bash
# 1. Clone repositori
git clone https://github.com/charlydwisaputra/websiteNU.git
cd websiteNU

# 2. Pasang dependensi
composer install
npm install

# 3. Siapkan environment
cp .env.example .env
php artisan key:generate
```

Buka `.env`, lalu sesuaikan koneksi database (`DB_*`) dan `APP_URL`.

```bash
# 4. Migrasi database (tambahkan --seed bila tersedia seeder)
php artisan migrate

# 5. Tautkan storage agar unggahan (logo, foto, video) dapat diakses
php artisan storage:link

# 6. Jalankan aplikasi
npm run dev
php artisan serve
```

Aplikasi berjalan di `http://localhost:8000`.

Untuk build produksi:

```bash
npm run build
```

## Konfigurasi Konten

Teks halaman **Tentang** (deskripsi, sejarah, visi, misi, kegiatan rutin, koordinat peta) dikelola terpusat di:

```
config/organisasi.php
```

Setelah mengubah file tersebut, bersihkan cache konfigurasi:

```bash
php artisan config:clear
```

Koordinat peta juga dapat diatur lewat `.env`:

```env
ORGANISASI_LAT=-7.4218
ORGANISASI_LNG=109.1608
```

Panduan lengkap pengelolaan konten dan banner video ada di [docs/PANDUAN-ADMIN.md](docs/PANDUAN-ADMIN.md).

## Pengujian

```bash
php artisan test
```

## Struktur Proyek

```
app/         Logika aplikasi (model, controller, dll.)
config/      Konfigurasi, termasuk organisasi.php
database/    Migrasi dan seeder
lang/        Berkas bahasa
public/      Aset publik (gambar, video, brand)
resources/   View Blade, CSS, JS
routes/      Definisi rute
tests/       Pengujian otomatis
```

## Kredit Media

Atribusi, lisensi, dan sumber seluruh gambar, video, dan logo yang dipakai tercatat di [CREDITS.md](CREDITS.md). Lambang Nahdlatul Ulama dan logo banom digunakan hanya untuk representasi resmi organisasi sesuai pedoman NU dan tidak boleh diubah bentuknya.

## Lisensi

Kerangka kerja Laravel berlisensi [MIT](https://opensource.org/licenses/MIT). Aset brand NU dan media lain mengikuti ketentuan pada [CREDITS.md](CREDITS.md).
