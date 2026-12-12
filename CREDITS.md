# Kredit Media

Dokumentasi atribusi, lisensi, dan sumber media (gambar, video, logo) yang digunakan di dalam proyek website NU Ranting Kalisari.

## Tabel Kredit Media

| Berkas | Jenis | Pembuat | Sumber (URL) | Lisensi | Dipakai di |
| --- | --- | --- | --- | --- | --- |
| `public/images/brand/logo-nu.svg`<br>`public/images/brand/logo-nu.png`<br>`public/images/brand/logo-nu-sm.png`<br>`public/images/brand/favicon.ico` | Lambang Resmi Organisasi | KH. Ridwan Abdullah (1927) / Digitalisasi Vektor PBNU | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nahdlatul_Ulama_Logo.svg) | Hak Cipta Resmi Nahdlatul Ulama | Navbar, Footer, Favicon, Login, Rail Admin, Kartu Anggota |
| `public/images/banom/MuslimatNU.png`<br>`public/images/banom/FATAYAT-NU.png`<br>`public/images/banom/GP-Ansor.png`<br>`public/images/banom/IPNU.png`<br>`public/images/banom/IPPNU.png`<br>`public/images/banom/PMII.png` | Logo Banom Bawaan (Fallback) | Pimpinan Pusat masing-masing Banom NU | Internal Banom / Konfigurasi Organisasi | Hak Cipta Resmi Banom | Fallback permanen Beranda, Ekosistem, Tentang, Admin |
| `public/images/banner-1.jpg`<br>(dan turunannya: `banner-1-1920.webp`, `banner-1-1280.webp`, `banner-1-768.webp`, `banner-1-1920.jpg`, serta foto Sejarah: `sejarah-1200.webp`, `sejarah-768.webp`, `sejarah.jpg`) | Foto | Vladimir Srajber | [Pexels](https://www.pexels.com/photo/aerial-view-of-a-rural-landscape-with-fields-and-trees-28000463/) | Pexels License | Banner & foto Sejarah Singkat halaman Tentang |
| `public/videos/village_sample.mp4` | Video | Mixkit (marcolopez) | [Mixkit](https://mixkit.co/free-stock-video/village-surrounded-by-fields-seen-from-the-air-3874/) | Mixkit Stock Video Free License | Banner video Beranda |
| `public/images/flag-nu.jpg` | Foto/desain | Dokumentasi NU | Aset internal pengurus | Hak internal organisasi | Latar samar kartu Visi di halaman Tentang |
| `public/images/warta-placeholder.svg` | Ilustrasi vektor / SVG | Tim Pengembang NU Kalisari | Aset internal proyek | MIT License | Gambar pengganti warta tanpa foto |
| `storage/app/public/logo-organisasi/*` | Logo Banom Unggahan Admin | Pimpinan Pusat masing-masing Banom NU / Admin | Panel Admin Banom (`/admin/banom`) | Hak Cipta Resmi Banom | Ekosistem, Beranda, Tentang, Admin |
| `storage/app/public/galeri/placeholder.svg` | Ilustrasi vektor / SVG | Tim Pengembang NU Kalisari | Aset internal proyek | MIT License | Gambar pengganti galeri tanpa foto |
| `storage/app/public/galeri/*` | Foto kegiatan | Pengurus / Kontributor Dokumentasi | Unggahan admin Galeri | Hak cipta dokumentasi PRNU Kalisari | Galeri dokumentasi & cuplikan Tentang |
| `storage/app/public/photos/anggota/*` | Foto profil anggota/pengurus | Masing-masing anggota | Unggahan pengguna SIM NU Kalisari | Hak pribadi / Penggunaan internal SIM | Profil pengurus & kartu anggota |
| `storage/app/public/photos/berita/*` | Foto warta / berita | Kontributor Warta NU Kalisari | Panel Admin Warta (`/admin/berita`) | Hak cipta warta PRNU Kalisari | Artikel warta & berita publik |

## Pedoman Lambang Resmi NU dan Aset Brand

### Berkas brand yang wajib ada

Aset brand permanen disimpan di `public/images/brand/` dan dipanggil dengan helper `asset()`:

- `logo-nu.png`: lambang resmi NU transparan (resolusi tinggi) untuk navbar, footer, halaman login, panel admin, dan kartu tanda anggota (KTA).
- `logo-nu-sm.png`: lambang berukuran 128px untuk favicon PNG dan apple-touch-icon.
- `logo-nu.svg`: berkas master vektor.
- `favicon.ico` dan `public/favicon.ico`: favicon multi-resolusi (16, 32, 48px).
- `public/images/banom/`: logo bawaan 6 banom (`MuslimatNU.png`, `FATAYAT-NU.png`, `GP-Ansor.png`, `IPNU.png`, `IPPNU.png`, `PMII.png`) sebagai fallback otomatis bila berkas di storage belum ada.

### Fallback logo banom

Logo banom yang diunggah admin disimpan di `storage/app/public/logo-organisasi`. Pada instalasi baru, jalankan `php artisan storage:link`. Jika symlink belum ada, `Banom::resolveLogoUrl()` otomatis memakai logo bawaan di `public/images/banom/` sehingga tidak ada gambar rusak.

### Sumber dan makna lambang

- **Pencipta:** KH. Ridwan Abdullah (1927), menjelang Muktamar NU ke-2 di Surabaya.
- **Landasan resmi:** AD/ART Nahdlatul Ulama Bab IV tentang Lambang dan Bendera.
- **Makna:**
  1. **Bola dunia:** tempat manusia hidup, mengabdi, dan beribadah kepada Allah SWT.
  2. **Tali tambang melingkar:** *habluminallah* dan *habluminannas*, persatuan (*ukhuwah Islamiyah, wathaniyah, basyariyah*).
  3. **Sembilan bintang:** satu bintang besar di puncak melambangkan Nabi Muhammad SAW; empat bintang di atas melambangkan Khulafaur Rasyidin; empat bintang di bawah melambangkan empat Imam Mazhab; sembilan bintang juga melambangkan Wali Songo.
  4. **Kaligrafi Arab "Nahdlatul Ulama":** tertulis melintang melintasi bumi.
- **Larangan:** bentuk, kemiringan bumi, jumlah lilitan tali, dan susunan bintang tidak boleh diubah atau didistorsi. Sumber vektor resmi: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nahdlatul_Ulama_Logo.svg).

## Catatan Lisensi

- [Pexels License](https://www.pexels.com/license/)
- [Mixkit Stock Video Free License](https://mixkit.co/license/)
- **Tanggal pengecekan lisensi:** 18 Oktober 2026
- Ketentuan platform pihak ketiga dapat berubah sewaktu-waktu. Periksa ulang langsung pada halaman sumbernya.

## Catatan Penggunaan

1. Media pihak ketiga (foto resolusi tinggi dan video mentah) tidak didistribusikan ulang sebagai unduhan terpisah dan tidak diperjualbelikan. Media hanya dipakai sebagai elemen tampilan di situs NU Ranting Kalisari.
2. Lambang NU dan logo banom (Muslimat NU, Fatayat NU, GP Ansor, IPNU, IPPNU, PMII) digunakan semata-mata untuk representasi resmi organisasi dan syiar dakwah kemasyarakatan sesuai pedoman NU.
3. **Verifikasi koordinat peta:** nilai default di `config/organisasi.php` (`-7.4218, 109.1608`) mengacu pada titik pusat Desa Kalisari, Cilongok. Sesuaikan dengan lokasi fisik sekretariat PRNU Kalisari melalui `SiteSetting` atau konfigurasi.

## Cara Menambah Media Baru

Setiap media baru di `public/` atau `storage/app/public/` wajib dicatat di tabel di atas:

1. Pastikan sumbernya mengizinkan penggunaan bebas atau ada izin tertulis.
2. Catat nama berkas, jenis, pembuat, URL sumber (tanpa parameter pelacak seperti `utm_*`), lisensi, dan lokasi pemakaian.
3. Jika pembuat atau sumber belum pasti, tandai `TODO: isi` dan lengkapi secepatnya. Jangan mengarang informasi pembuat atau lisensi.
