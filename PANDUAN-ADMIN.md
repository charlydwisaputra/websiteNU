# Panduan Admin

## Mengubah Konten Halaman Tentang

Seluruh teks statis pada `/tentang` bersumber dari satu berkas: `config/organisasi.php`.

1. Buka `config/organisasi.php`.
2. Cari kunci yang ingin diubah (setiap bagian diberi komentar penjelasan):
   - `tentang_deskripsi`: kalimat pembuka di banner.
   - `sejarah`: array paragraf sejarah (boleh tambah/kurang elemen).
   - `sejarah_kutipan`: kutipan dalam kotak blockquote.
   - `visi`: pernyataan visi.
   - `misi`: array butir misi.
   - `kegiatan_rutin`: array kartu kegiatan (nama, jadwal, lokasi, peserta, icon).
   - `peta.lat`, `peta.lng`, `peta.zoom`: koordinat dan zoom peta.
3. Simpan, lalu jalankan:

   ```bash
   php artisan config:clear
   ```

   Di produksi, lanjutkan dengan `php artisan config:cache`.

**Catatan**
- Jangan ubah teks langsung di `resources/views/tentang.blade.php`; Blade hanya membaca variabel dari controller.
- Data **pengurus** (Syuriyah & Tanfidziyah) diambil dari tabel `anggota` (`is_pengurus = true`, status Aktif). Ubah lewat panel admin, menu Data Anggota.
- Koordinat juga bisa diatur lewat `.env`: `ORGANISASI_LAT` dan `ORGANISASI_LNG`.

## Mengganti Banner Video Beranda

1. Buka **Pengaturan Situs**: `/admin/pengaturan`.
2. Di seksi **Banner Video Beranda (Hero Media)**:
   - **Video Banner Desktop**: MP4 atau WebM, maks. 15 MB.
   - **Video Banner Mobile (opsional)**: video potret untuk HP, MP4 atau WebM, maks. 15 MB. Jika kosong, versi desktop dipakai.
   - **Gambar Poster Hero**: WebP atau JPG, maks. 4 MB. Tampil saat video dimuat atau saat pengunjung memakai mode hemat data.
3. Klik **Simpan Pengaturan**. Berkas tersimpan di `storage/app/public/hero` dan berkas lama dibersihkan otomatis.
4. Untuk kembali ke default (`public/videos/village_sample.mp4` dan `public/images/banner-1-*.webp`), centang **Hapus video/poster ini** lalu simpan.

## Spesifikasi Video yang Disarankan

- **Format:** MP4 (H.264) dan/atau WebM (VP9)
- **Resolusi desktop:** 1920x1080 (16:9)
- **Resolusi mobile:** 1080x1920 (9:16) atau 720x1280
- **Frame rate:** 24 sampai 30 fps
- **Durasi:** 10 sampai 20 detik, looping mulus
- **Bitrate:** desktop 1,5 sampai 2,5 Mbps (target < 8 MB); mobile 800 kbps sampai 1,2 Mbps (target < 4 MB)
- **Audio:** hapus sepenuhnya untuk menghemat ukuran berkas

## Contoh Kompresi dengan FFmpeg

MP4 H.264 (tanpa audio, faststart):

```bash
ffmpeg -i input_mentah.mp4 -an -vcodec libx264 -crf 26 -preset slow -movflags +faststart -vf "scale=1920:-2" hero_desktop.mp4
```

WebM VP9 (lebih ringan):

```bash
ffmpeg -i input_mentah.mp4 -an -c:v libvpx-vp9 -crf 32 -b:v 0 -vf "scale=1920:-2" hero_desktop.webm
```

Versi vertikal untuk mobile:

```bash
ffmpeg -i input_mentah_mobile.mp4 -an -vcodec libx264 -crf 27 -preset slow -movflags +faststart -vf "scale=720:1280:force_original_aspect_ratio=increase,crop=720:1280" hero_mobile.mp4
```

Ekstrak poster dari detik pertama:

```bash
# WebP
ffmpeg -ss 00:00:01 -i hero_desktop.mp4 -vframes 1 -q:v 80 hero_poster.webp

# JPEG
ffmpeg -ss 00:00:01 -i hero_desktop.mp4 -vframes 1 -q:v 2 hero_poster.jpg
```
