# Pengelola Tugas Pelajaran

Aplikasi web untuk mencatat tugas sekolah atau kuliah, memantau deadline, dan menghitung nilai.
Dibuat untuk semua pelajar (SD, SMP, SMA/SMK, dan mahasiswa). Berjalan di browser HP maupun komputer, tanpa login dan tanpa server.

**Alamat web:**`https://github.com/Zakapraburiau/projek/tree/main/web%20projek`_

## Fitur

### Tugas
- Tambah tugas: mata pelajaran, judul, tanggal dan jam deadline, prioritas (Tinggi, Sedang, Rendah), catatan.
- Tombol tanggal cepat: Hari ini, Besok, +3 hari, +1 minggu.
- Daftar tugas diurutkan menurut deadline, lalu prioritas. Filter: Aktif, Selesai, Semua.
- Label sisa waktu pada setiap tugas (misalnya "2 hari lagi", "HARI INI", "TERLAMBAT 1 hari").
  Tugas mendesak ditandai kuning, tugas terlambat merah, dan tugas selesai abu-abu.
- Ringkasan di atas daftar: total tugas, masih aktif, persen selesai (termasuk yang tepat waktu), dan jumlah terlambat.
- Kemajuan per mata pelajaran.
- Tandai selesai, hapus (dengan konfirmasi dua kali ketuk), salin seluruh data sebagai CSV untuk Excel atau Google Sheets.
- Tombol **Isi contoh data** untuk mencoba atau demo.

### Pengingat deadline
- Pengingat bertahap: saat sisa 3 hari, 1 hari, 1 jam, dan saat deadline terlewat. Pengingat tiap tugas hanya muncul sekali per tahap.
- Anda bisa memilih mulai mengingatkan dari 3 hari, 1 hari, atau 1 jam sebelum deadline.
- Bentuk pengingat: kotak pesan di halaman, bunyi, getar (Android), judul tab berkedip, dan notifikasi sistem jika diizinkan.
- Tombol **Tes pengingat** untuk mencoba semuanya.

### Hitung nilai
- Tulis nilai 0 sampai 100, dipisah spasi atau satu per baris. Koma boleh dipakai sebagai desimal (contoh `78,5`).
- Hasil langsung muncul sebagai penjumlahan, misalnya `85 + 90 + 78,5 = 253,5`.
- Ditampilkan juga: jumlah, banyak nilai, rata-rata, nilai tertinggi, dan nilai terendah.
- Nilai yang salah (bukan angka atau di luar 0 sampai 100) ditolak dengan pesan yang jelas.

### Pomodoro
- Timer fokus dengan durasi 1 sampai 120 menit. Pilihan cepat: 25, 15, Istirahat 5, dan Tes 1 menit.
- Bunyi dan notifikasi saat waktu habis.

### Lainnya
- Tema terang dan gelap.
- Data tersimpan otomatis di browser pemakai.
- Bisa dibuka tanpa internet setelah dibuka sekali.
- Bisa dipasang ke layar utama HP seperti aplikasi.

## Isi folder

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (tampilan, gaya, dan program JavaScript dalam satu berkas) |
| `sw.js` | Service worker: notifikasi di Android dan mode offline |
| `manifest.webmanifest` | Data agar web bisa dipasang seperti aplikasi |
| `icon-192.png`, `icon-512.png` | Ikon aplikasi |
| `README.md` | Penjelasan ini |

## Cara menjalankan di komputer
- Klik dua kali `index.html`, atau
- jalankan `python -m http.server 8000` di folder ini, lalu buka `http://localhost:8000`.
  (Cara ini dibutuhkan agar service worker dan notifikasi sistem aktif.)

## Cara menaruhnya di internet (GitHub Pages)
1. Buat repository **Public** di GitHub, lalu kirim semua berkas di folder ini ke repository tersebut
   (`index.html` harus berada langsung di folder utama repository).
2. Buka **Settings → Pages**. Pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
3. Tunggu 1 sampai 3 menit. Alamat web muncul di halaman Pages, lalu tulis di bagian "Alamat web" di atas.

## Catatan penting
- **Data tersimpan di browser masing-masing pemakai.** Data di satu HP tidak terlihat di HP lain, dan hilang jika data browser dihapus.
- **Pengingat hanya jalan selama halaman atau aplikasi terbuka.** Jika browser ditutup total atau layar terkunci lama, HP bisa menghentikan halaman sehingga pengingat tidak muncul.
- Di iPhone, notifikasi sistem hanya bisa dipakai jika web ditambahkan ke layar utama (iOS 16.4 ke atas), dan getar dari web tidak tersedia.
- Setelah mengubah `index.html`, naikkan angka pada `const VERSI = 'tp-v1';` di `sw.js` (misalnya `tp-v2`) agar HP mengambil berkas terbaru.

## Teknologi
HTML, CSS, dan JavaScript murni, tanpa library tambahan. Penyimpanan memakai `localStorage`. Notifikasi memakai Notification API dan service worker.
