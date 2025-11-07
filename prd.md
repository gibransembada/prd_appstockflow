**Product Requirements Document (PRD)**

**Nama Produk:** BeanStock - Aplikasi Pengelola Stok Bahan Coffeeshop

**Versi:** 1.1
**Tanggal:** 26 Mei 2024
**Penulis:** [Gibran Sembada]

---

**1. Pendahuluan**

Dokumen ini menjelaskan persyaratan fungsional dan non-fungsional untuk pengembangan aplikasi seluler "BeanStock". Aplikasi ini dirancang untuk menjadi solusi manajemen stok bahan baku yang sederhana, ringan, dan efisien bagi coffeeshop atau restoran. Tujuan utamanya adalah membantu UMKM mengelola pemasukan dan pengeluaran stok secara real-time untuk mencegah kekurangan bahan (stock-out), meningkatkan efisiensi operasional, sekaligus menyediakan model monetisasi yang berkelanjutan.

**2. Tujuan Produk**

*   Mempermudah pencatatan stok bahan baku yang masuk dari supplier.
*   Memfasilitasi pencatatan penggunaan bahan baku oleh departemen Kitchen dan Bar.
*   Menyediakan visibilitas real-time terhadap sisa stok bahan baku.
*   Mengurangi risiko kekurangan stok dan memastikan ketersediaan bahan.
*   Menyediakan antarmuka yang intuitif dan ringan untuk kemudahan penggunaan oleh staf coffeeshop.
*   Membangun model bisnis yang berkelanjutan melalui fitur-fitur premium yang memberikan nilai tambah signifikan kepada pengguna.

**3. Target Pengguna**

*   **Primer:** Pemilik, Manajer, atau Admin Coffeeshop/Restoran (pengelola utama data stok, pengambil keputusan pembelian fitur premium).
*   **Sekunder:** Staf Kitchen/Bar (pencatat penggunaan bahan harian).

**4. Lingkup Fungsionalitas (Core Features & Premium Features)**

Aplikasi ini akan mengimplementasikan model **Freemium**, di mana fitur dasar tersedia secara gratis dan fitur lanjutan tersedia melalui langganan premium.

**4.1. Fitur Gratis (Core Free Features):**

*   **FR.1: Manajemen Pengguna (Single User / Admin)**
    *   **FR.1.1:** Pengguna dapat melakukan login dengan `username` dan `password`.
    *   **FR.1.2:** Pengguna dapat logout dari aplikasi.
    *   **FR.1.3:** Hanya satu akun pengguna (Admin) yang dapat mengakses aplikasi.
*   **FR.2: Manajemen Bahan Baku (Terbatas)**
    *   **FR.2.1:** Pengguna dapat menambahkan **hingga 20** jenis bahan baku baru dengan `Nama Bahan`, `Kategori`, `Satuan Dasar`, dan `Batas Minimum Stok`.
    *   **FR.2.2:** Pengguna dapat mengedit detail bahan baku yang sudah ada.
    *   **FR.2.3:** Pengguna dapat menghapus bahan baku (dengan validasi jika ada transaksi terkait).
    *   **FR.2.4:** Pengguna dapat mendefinisikan dan mengelola `Kategori` bahan baku (Tambah/Edit/Hapus).
    *   **FR.2.5:** Pengguna dapat mendefinisikan dan mengelola `Satuan Dasar` (Units) yang tersedia dalam sistem (Tambah/Edit/Hapus).
    *   **FR.2.6:** Pengguna dapat mendefinisikan `Aturan Konversi Satuan` spesifik untuk setiap bahan baku. Sistem akan menggunakan aturan ini.
*   **FR.3: Pemasukan Stok (Terbatas)**
    *   **FR.3.1:** Pengguna dapat mencatat pemasukan bahan baku (total **hingga 50 transaksi** per bulan) dengan memilih `Bahan Baku`, `Kuantitas`, `Tanggal Masuk`, `Supplier`, dan `Nomor Resi`.
    *   **FR.3.2:** Sistem akan secara otomatis memperbarui jumlah stok saat ini.
    *   **FR.3.3:** Pengguna dapat melihat riwayat semua pemasukan stok (terbatas pada 30 hari terakhir).
*   **FR.4: Pengeluaran Stok (Terbatas)**
    *   **FR.4.1:** Pengguna dapat mencatat penggunaan bahan baku (total **hingga 50 transaksi** per bulan) dengan memilih `Bahan Baku`, `Kuantitas`, `Divisi` (Kitchen/Bar), dan `Tanggal & Waktu Penggunaan`.
    *   **FR.4.2:** Sistem akan secara otomatis mengurangi jumlah stok saat ini.
    *   **FR.4.3:** Pengguna dapat melihat riwayat semua penggunaan stok (terbatas pada 30 hari terakhir).
*   **FR.5: Monitoring Stok (Dasar)**
    *   **FR.5.1:** Dashboard menampilkan ringkasan stok: jumlah item, item menipis, total penerimaan/pengeluaran hari ini.
    *   **FR.5.2:** Menampilkan daftar lengkap bahan baku dengan `Nama`, `Kategori`, `Sisa Stok Saat Ini`, dan `Status` (Normal/Menipis).
    *   **FR.5.3:** Item "Menipis" ditandai secara visual.
    *   **FR.5.4:** Pengguna dapat mencari bahan baku berdasarkan nama.
    *   **FR.5.5:** Pengguna dapat memfilter daftar stok berdasarkan `Kategori` atau `Status`.

**4.2. Fitur Premium (Requires Subscription):**

*   **PR.1: Unlimited Items & Transactions:**
    *   **PR.1.1:** Hapus batasan jumlah bahan baku yang dapat ditambahkan (tidak terbatas).
    *   **PR.1.2:** Hapus batasan jumlah transaksi `StockIns` dan `StockOuts` per bulan (tidak terbatas).
    *   **PR.1.3:** Akses riwayat transaksi `StockIns` dan `StockOuts` tidak terbatas periode waktu.
*   **PR.2: Multi-User & Role Management:**
    *   **PR.2.1:** Admin dapat menambahkan beberapa pengguna (misal: Staf Kitchen, Staf Bar) dengan hak akses yang berbeda.
    *   **PR.2.2:** Tentukan peran dengan izin khusus (misal: Staf Kitchen hanya bisa mencatat `StockOuts` dari kategori makanan, tidak bisa melihat harga beli atau mengubah bahan baku).
*   **PR.3: Cloud Sync & Backup:**
    *   **PR.3.1:** Sinkronisasi data otomatis ke cloud, memungkinkan akses dari beberapa perangkat (tablet, ponsel lain).
    *   **PR.3.2:** Fitur backup dan restore data berbasis cloud untuk mencegah kehilangan data lokal.
    *   **PR.3.3:** Data tetap aman dan tersedia bahkan jika perangkat hilang atau rusak.
*   **PR.4: Laporan & Analitik Lanjutan:**
    *   **PR.4.1:** Laporan stok masuk/keluar yang lebih detail dengan filter lanjutan (per supplier, per divisi, per bahan).
    *   **PR.4.2:** Grafik tren penggunaan bahan baku.
    *   **PR.4.3:** Laporan estimasi biaya bahan baku per periode.
    *   **PR.4.4:** Export laporan ke format CSV/Excel.
*   **PR.5: Notifikasi & Peringatan Dini:**
    *   **PR.5.1:** Notifikasi push untuk stok yang menipis.
    *   **PR.5.2:** Notifikasi untuk bahan baku yang mendekati tanggal kedaluwarsa (memerlukan penambahan atribut `expiry_date` pada `StockIns` di masa depan).
*   **PR.6: Dukungan Prioritas:**
    *   **PR.6.1:** Akses ke dukungan pelanggan dengan waktu respons yang lebih cepat.

**5. Persyaratan Non-Fungsional**

*   **NFR.1. Kinerja:**
    *   NFR.1.1: Waktu respons untuk operasi CRUD (Create, Read, Update, Delete) stok dan bahan baku harus kurang dari 1 detik.
    *   NFR.1.2: Waktu loading halaman utama/dashboard harus kurang dari 2 detik.
    *   NFR.1.3: Penggunaan memori harus dioptimalkan untuk perangkat seluler kelas menengah.
*   **NFR.2. Ketersediaan:**
    *   NFR.2.1: Aplikasi harus mendukung "offline-first" melalui database lokal (Drift), memungkinkan fungsionalitas inti berjalan tanpa koneksi internet.
    *   NFR.2.2: Fitur Cloud Sync harus memiliki tingkat ketersediaan tinggi (misal: 99.9%).
*   **NFR.3. Skalabilitas:**
    *   NFR.3.1: Arsitektur aplikasi harus dirancang untuk mendukung penambahan fitur di masa mendatang (misal: multi-outlet, integrasi POS) dengan upaya minimal.
    *   NFR.3.2: Backend cloud (jika digunakan untuk Cloud Sync) harus scalable untuk menangani pertumbuhan pengguna.
*   **NFR.4. Keamanan:**
    *   NFR.4.1: Kata sandi pengguna harus disimpan dalam bentuk hash.
    *   NFR.4.2: Data lokal harus dilindungi dari akses yang tidak sah semaksimal mungkin dalam lingkungan seluler.
    *   NFR.4.3: Data yang disinkronkan ke cloud harus dienkripsi saat transit dan saat disimpan (at rest).
*   **NFR.5. Usability (Kemudahan Penggunaan):**
    *   NFR.5.1: Antarmuka pengguna harus intuitif, minimalis, dan mudah dipahami oleh pengguna dengan latar belakang non-teknis.
    *   NFR.5.2: Alur kerja untuk mencatat stok masuk dan keluar harus efisien dan memerlukan input minimal.
    *   NFR.5.3: Pesan kesalahan atau konfirmasi harus jelas dan membantu.
*   **NFR.6. Kompatibilitas:**
    *   NFR.6.1: Aplikasi harus kompatibel dengan Android 10 ke atas dan iOS 14 ke atas.

**6. Model Data (Referensi ERD)**

Mengacu pada Entity-Relationship Diagram (ERD) yang telah kita bahas sebelumnya. Untuk mendukung fitur premium seperti Multi-User, entitas `Users` perlu diperluas dengan atribut `role` atau dibuatkan tabel `UserRoles`. Untuk Cloud Sync, perlu ada mekanisme `last_sync_timestamp` pada setiap transaksi atau bahan baku.

**7. UI/UX - Gambaran Umum**

*   **Tema:** Bersih, modern, dan fungsional dengan palet warna yang menenangkan.
*   **Navigasi:** Bottom Navigation Bar untuk akses cepat ke fitur utama, Drawer untuk pengaturan, laporan, dan bagian "Upgrade ke Premium".
*   **Promosi Premium:** Area khusus di dashboard atau melalui pop-up yang soft-selling untuk mempromosikan fitur premium dan mendorong upgrade. Fitur-fitur premium yang terkunci harus terlihat tetapi tidak dapat diakses tanpa langganan, dengan tombol "Upgrade" yang jelas.

