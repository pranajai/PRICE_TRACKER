# 🛒 Price Tracker — Aplikasi Pelacak & Perbandingan Harga Barang

**Price Tracker** adalah aplikasi berbasis *Command Line Interface* (CLI) yang dibangun menggunakan bahasa pemrograman Python untuk mencatat, mengelola, membandingkan, dan menganalisis riwayat harga barang di berbagai toko. Seluruh data disimpan secara lokal dalam file teks (`data_harga.txt`) berformat delimiter pipa (`|`).

---

## 👥 Pembagian Tugas Kelompok

| Anggota | Persentase | Fokus Pengerjaan & Kontribusi |
| :--- | :---: | :--- |
| **Rian** | **40%** | Perancangan struktur data, deteksi path & operasi baca/simpan file (`data_harga.txt`) dengan penanganan error format, implementasi algoritma *Insertion Sort* & *Binary Search*, serta fitur CRUD (Tambah, Lihat, Cari, Ubah, Hapus data). |
| **Aisyah** | **30%** | Pengembangan fitur perbandingan harga antar toko, pelacakan riwayat kenaikan/penurunan harga berdasarkan urutan catatan ID, dan perhitungan statistik toko paling hemat. |
| **Mutiah** | **30%** | Validasi input pengguna (nominal harga positif & teks non-kosong), pemformatan mata uang Rupiah, fitur ekspor laporan ke `laporan_harga.txt`, serta penyusunan dataset dan dokumentasi. |

---

## ✨ Fitur Utama

1. **Tambah Data** — Menampilkan daftar kategori yang sudah tersedia, lalu menambahkan catatan harga barang baru (kategori, nama barang, toko, dan harga) dengan ID otomatis.
2. **Lihat Data** — Menampilkan seluruh data dalam tabel terformat beserta jumlah total data, dengan 6 pilihan pengurutan (ID, Barang, Termurah, Termahal, Kategori, dan Toko).
3. **Cari Data** — Mencari catatan berdasarkan kata kunci (nama barang, toko, atau kategori) maupun pencarian cepat berdasarkan ID.
4. **Ubah Data** — Memperbarui rincian kategori, nama barang, toko, atau harga pada ID tertentu.
5. **Hapus Data** — Menghapus entri data yang dipilih dengan langkah konfirmasi keamanan (`y/n`).
6. **Bandingkan Harga Antar Toko** — Menampilkan perbandingan harga terbaru suatu barang di berbagai toko sekaligus menghitung selisih nominal dan persentase penghematan.
7. **Riwayat Harga** — Melacak histori perubahan harga (naik, turun, atau tetap) suatu barang di toko tertentu berdasarkan urutan catatan ID, lengkap dengan harga terendah, tertinggi, dan rata-rata.
8. **Statistik Toko** — Menghitung peringkat toko yang paling sering menawarkan harga termurah untuk barang yang dijual di minimal 2 toko.
9. **Ekspor Laporan** — Menyimpan ringkasan perbandingan harga terbaru semua barang ke dalam file `laporan_harga.txt`.

---

## 📁 Struktur Proyek

```text
price-tracker/
├── price_tracker.py     # Kode utama aplikasi Price Tracker
├── data_harga.txt       # Database penyimpanan data harga barang
├── laporan_harga.txt    # Hasil ekspor laporan perbandingan harga
└── README.md            # Dokumentasi proyek
```

---

## ⚙️ Algoritma & Konsep Teknis

* **File Handling (`File I/O`) & Path Detection**: Menggunakan `__file__` agar `data_harga.txt` selalu dibaca dari direktori yang sama dengan skrip, dilengkapi validasi 5 atribut (`id|kategori|barang|toko|harga`) dan *exception handling* untuk melewati baris yang formatnya tidak sesuai.
* **Insertion Sort (`urutkan`)**: Mengurutkan daftar data secara *ascending* maupun *descending* berdasarkan berbagai kriteria tanpa bergantung pada fungsi *sorting* bawaan.
* **Binary Search (`cari_id`)**: Mencari data spesifik berdasarkan ID secara efisien pada daftar data yang telah diurutkan.
* **Input Validation**: Memastikan input teks tidak kosong (serta mengganti karakter `|` menjadi `-` agar tidak merusak pemisah kolom) dan input harga berupa bilangan bulat positif.

---

## 🚀 Cara Menjalankan Aplikasi

1. Pastikan **Python 3** sudah terinstal di perangkat kamu.
2. Clone repositori ini ke komputer lokal:
   ```bash
   git clone [https://github.com/pranajai/price-tracker.git](https://github.com/pranajai/price-tracker.git)
   cd price-tracker
   ```
3. Jalankan program melalui terminal atau command prompt:
   ```bash
   python price_tracker.py
   ```