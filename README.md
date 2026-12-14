# CivicPulse

CivicPulse adalah aplikasi Flask untuk menerima dan mengelola laporan masalah layanan publik di Kota Kendari. Aplikasi menggunakan model LSTM Keras untuk memprediksi kategori laporan, SQLite sebagai database lokal, dan MySQL sebagai opsi penerapan.

## Fitur saat ini

- Formulir laporan dengan nama, judul, deskripsi, wilayah, lokasi peta, dan foto opsional.
- Prediksi ke empat kategori: kerusakan jalan, kebersihan/drainase, taman/pengaturan lingkungan, serta listrik/PJU.
- Peringatan kemungkinan laporan duplikat dalam radius 100 meter untuk kategori yang sama, berdasarkan laporan terbuka dalam tujuh hari terakhir.
- Kode tiket untuk melacak status dan riwayat perubahan laporan.
- Halaman publik dengan ringkasan, peta sebaran, distribusi kategori, dan laporan terbaru.
- Administrator portal untuk mengubah kategori/status, melihat foto, dan mengunduh ekspor CSV.
- Foto JPEG, PNG, atau WebP hingga 5 MB; foto divalidasi dan diubah ukurannya sebelum disimpan.

## Kondisi dan batasan yang diketahui

Snapshot database SQLite lokal saat diperiksa pada 1 Desember 2026:

- Terdapat 23 laporan dan data telah mencakup kategori keempat.
- Ada 22 laporan berstatus `Terverifikasi` dan satu `Menunggu Verifikasi`.
- Beberapa laporan tentang lampu atau kabel listrik diprediksi sebagai kerusakan jalan dengan tingkat kepercayaan sekitar 88–94%.

Verifikasi status saat ini perlu diselesaikan dengan hati-hati. Kode aplikasi menetapkan status awal `Terverifikasi` jika keyakinan prediksi minimal 60%. Artinya, status tersebut belum tentu menunjukkan pemeriksaan petugas. Nilai prediksi yang tinggi juga tidak menjamin kategori benar.

Lakukan kategori model sebagai saran sampai prediksi diuji dengan data berlabel petugas dan alur verifikasi diperjelas.

Angka di atas hanya snapshot database lokal dan dapat berubah; bukan klaim jumlah atau kualitas data produksi. Belum tersedia rangkaian uji regresi otomatis di folder aplikasi.

## Berjalan secara lokal

Gunakan Python 3.12 dengan CPU TensorFlow.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# Buat administrator pertama kali
$env:CIVICPULSE_ADMIN_PASSWORD = "kata-sandi-anda"
python app.py
```

Aplikasi lokal berjalan di:

```text
http://127.0.0.1:5000
```

Database SQLite lokal diinisialisasi secara otomatis saat aplikasi berjalan di luar mode produksi. Admin pertama dibuat hanya jika belum ada admin di database.

Model memerlukan file berikut di folder aplikasi:

- `civicpulse_lstm.keras`
- `tokenizer.json`
- `label_classes.json`

Model metadata menetapkan panjang urutan masukan 30 token dan harus konsisten dengan model keluaran.

## Konfigurasi

Berikut variabel lingkungan yang digunakan dalam aplikasi:

| Variabel | Fungsi |
|---|---|
| `FLASK_SECRET_KEY` | Kunci sesi Flask. Wajib di produksi dan minimal 32 karakter. |
| `FLASK_ENV` | Atur `production` untuk mode produksi. |
| `FLASK_DEBUG` | Aktifkan debug lokal dengan `1`, `true`, atau `yes`; jangan aktifkan di produksi. |
| `CIVICPULSE_ADMIN_PASSWORD` | Kata sandi untuk membuat admin pertama; minimal 12 karakter. |
| `CIVICPULSE_ADMIN_EMAIL` | Email admin pertama; bawaan `admin@civicpulse.id`. |
| `CIVICPULSE_ADMIN_NAME` | Nama admin pertama; default `Administrator CivicPulse`. |
| `MYSQL_HOST` | Jika diatur, gunakan MySQL alih-alih SQLite. |
| `MYSQL_PORT` | Port MySQL; default `3306`. |
| `MYSQL_USER` | Pengguna MySQL; default `root`. |
| `MYSQL_PASSWORD` | Kata sandi MySQL. |
| `MYSQL_DATABASE` | Basis data MySQL; default `civicpulse_db`. |
| `SESSION_COOKIE_SECURE` | Kontrol atribut cookie `Secure`; default aktif di produksi. |
| `RATELIMIT_STORAGE_URI` | Penyimpanan Flask-Limiter; bawaan `memory://`. Gunakan penyimpanan bersama, misalnya Redis, jika penerapan menggunakan beberapa pekerja. |

Jangan menyimpan rahasia atau kata sandi produksi di repositori. Untuk produksi, gunakan HTTPS dan secret manager dari penerapan platform.

## Basis data dan penyebaran

SQLite digunakan ketika `MYSQL_HOST` tidak diatur. Untuk MySQL, atur variabel `MYSQL_*` di atas.

Inisialisasi skema dan admin pertama di produksi dengan:

```bash
flask --app app init-db
```

Pastikan database credentials sudah tersedia sebelum menjalankan perintah tersebut. Jika foto harus bertahan setelah restart, gunakan penyimpanan persisten untuk `static/uploads`.

Contoh menjalankan dengan Gunicorn:

```bash
python -m pip install gunicorn
gunicorn --bind 0.0.0.0:${PORT:-8000} app:app
```

## Endpoint utama

| Metode | Jalur | Keterangan |
|---|---|---|
| GET, POST | `/` | Halaman publik dan pengiriman laporan. |
| GET | `/api/tiket/<ticket_code>` | Status dan timeline tiket. |
| GET, POST | `/login` | Login administrator. |
| POST | `/logout` | Keluar dari administrator. |
| GET | `/admin` | Administrator dasbor; perlu masuk. |
| GET | `/admin/laporan/<id>/foto` | Foto laporan; perlu login. |
| POST | `/admin/verifikasi/<id>` | Memulihkan kategori/status; perlu masuk. |
| GET | `/admin/export-csv` | Ekspor CSV; perlu login. |

Endpoint POST dilindungi CSRF. Pengiriman laporan dibatasi lima kali per menit dan login lima kali per 15 menit per alamat klien.

## Pemeriksaan terakhir

Pemeriksaan manual pada 1 Desember 2026:

- Halaman publik dan login merespons `200`.
- Pelacakan tiket yang ada merespons `200` dan menyamarkan nama pelapor.
- Tiket yang tidak ditemukan merespons `404`.
- Dashboard tanpa login diarahkan ke halaman login.
- Browser menolak pengiriman formulir kosong.

Pemeriksaan ini adalah tes asap, bukan pengganti tes otomatis atau evaluasi kualitas model.

Tes klasifikasi yang disarankan berikutnya mencakup matriks konfusi dan presisi/recall per kategori pada data Kendari yang telah menjalankan operasi petugas, terutama pembedaan lampu jalan/PJU dan kerusakan jalan.
