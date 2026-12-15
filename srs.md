# Dokumen Kebutuhan Perangkat Lunak (SRS)

**Nama Sistem:** LabCorner  
**Versi Dokumen:** 1.0  
**Tanggal:** 15 Desember 2026  
**Status:** Draf Kebutuhan  

## 1. Pendahuluan

### 1.1 Tujuan
Dokumen ini mendeskripsikan kebutuhan fungsional dan nonfungsional Sistem Informasi LabCorner. Dokumen menjadi acuan bagi pengembang, penguji, administrator, dan pemangku kepentingan dalam memahami ruang lingkup, perilaku, serta batasan sistem.

### 1.2 Ruang Lingkup
LabCorner adalah aplikasi berbasis web untuk mendukung administrasi laboratorium, meliputi:

- autentikasi dan pengelolaan pengguna;
- pembagian peran dan hak akses;
- pengelolaan profil dan pengaturan aplikasi;
- master ruangan, laboratorium, fakultas, program studi, dan aset;
- penugasan laboran ke laboratorium;
- proposal peminjaman laboratorium dan aset;
- persetujuan, penolakan, pengambilan, pengembalian, dan penyelesaian peminjaman;
- pengajuan Bahan Habis Pakai (BHP), eviden, verifikasi, dan pelaporan;
- pemberitahuan, dashboard, serta laporan dan ekspor data.

### 1.3 Definisi dan Akronim

| Istilah | Definisi |
|---|---|
| CI4 | CodeIgniter versi 4 |
| Shield | Paket autentikasi dan otorisasi CodeIgniter |
| RBAC | Role-Based Access Control |
| BHP | Bahan Habis Pakai |
| Proposal | Pengajuan layanan peminjaman atau BHP |
| Laboran | Petugas administrasi operasional laboratorium |
| UUID | Pengidentifikasi unik yang digunakan pada beberapa entitas domain |
| Eviden | Dokumen atau bukti pendukung pengajuan atau pembelian BHP |

### 1.4 Referensi

- Source code aplikasi LabCorner dalam workspace saat ini.
- Konfigurasi RBAC pada `app/Config/AuthGroups.php`.
- Daftar rute pada `app/Config/Routes.php`.
- Migrasi basis data pada `app/Database/Migrations/`.
- CodeIgniter 4 dan CodeIgniter Shield.

### 1.5 Gambaran Umum Dokumen
Dokumen ini terdiri atas gambaran sistem, kebutuhan pengguna dan fungsional, kebutuhan data, kebutuhan antarmuka, kebutuhan kualitas, batasan, serta kriteria penerimaan.

## 2. Gambaran Umum

### 2.1 Product Perspective
LabCorner adalah aplikasi web mandiri yang dibangun sebagai sistem informasi pengelolaan layanan laboratorium. Sistem menjadi pusat pengelolaan data master, pengguna, hak akses, peminjaman, aset, pengajuan BHP, pemberitahuan, dan pelaporan.

Aplikasi memiliki komponen utama sebagai berikut:

- modul autentikasi dan otorisasi menggunakan CodeIgniter Shield;
- modul dashboard dan profil pengguna;
- modul master pengguna, role, ruangan, laboratorium, fakultas, program studi, aset, dan penugasan laboran;
- modul peminjaman laboratorium dan aset beserta riwayat persetujuan;
- modul pengajuan BHP, periode, eviden, verifikasi, dan audit;
- modul notifikasi, laporan, dan ekspor CSV.

LabCorner berinteraksi dengan pengguna melalui peramban web dan menyimpan data operasional pada basis data MySQL/MariaDB. Sistem juga menyimpan berkas pendukung, seperti foto, eviden BHP, dan aset pada penyimpanan file aplikasi.

### 2.2 Karakteristik Pengguna
Pengguna LabCorner dikelompokkan berdasarkan lima peran utama:

| Peran | Karakteristik dan tanggung jawab |
|---|---|
| Super Admin | Memiliki pengetahuan teknis dan administratif tingkat tinggi serta dapat mengelola seluruh konfigurasi, master data, pengguna, role, transaksi, dan laporan. |
| Kepala Laboratorium | Bertanggung jawab atas pengawasan operasional laboratorium, persetujuan peminjaman, peninjauan serta pencairan BHP, verifikasi eviden, dan pelaporan. |
| Laboran | Melaksanakan administrasi harian laboratorium, mengelola aset dan proposal peminjaman, mencatat pengambilan/pengembalian, serta mengajukan BHP. |
| Asisten Laboratorium | Membantu kegiatan laboratorium dan membutuhkan akses terbatas untuk melihat dashboard serta laporan yang diizinkan. |
| User | Pengguna umum atau pemohon yang dapat membuat dan memantau proposal peminjaman laboratorium atau aset. |

Pengguna diharapkan dapat mengoperasikan perangkat melalui peramban web. Tingkat kemampuan komputer pengguna dapat beragam, sehingga antarmuka harus sederhana, konsisten, responsif, dan dilengkapi pesan validasi yang jelas.

### 2.3 Lingkungan Operasi

- Sistem dijalankan pada server web dengan PHP 8.2 atau versi yang lebih baru.
- Aplikasi dibangun menggunakan framework CodeIgniter 4 dan CodeIgniter Shield.
- Basis data yang digunakan adalah MySQL/MariaDB melalui CodeIgniter Database.
- Pengguna mengakses aplikasi melalui peramban web pada perangkat desktop atau seluler.
- Antarmuka menggunakan template dashboard Stisla dengan HTML, CSS, dan JavaScript.
- Sistem menghasilkan berkas CSV untuk ekspor laporan.
- Berkas unggahan dan aset disimpan pada direktori aplikasi sesuai konfigurasi, seperti `public/uploads` atau `writable/uploads`.
- Sistem dapat dikonfigurasi untuk koneksi email guna mendukung pengujian atau pemberitahuan yang tersedia.

### 2.4 Batasan

- Sistem membutuhkan koneksi jaringan untuk diakses melalui peramban web.
- Hak akses dan aktivitas pengguna dibatasi oleh sesi login, role, serta permission RBAC.
- Data operasional harus tersimpan pada basis data yang tersedia.
- Ekspor laporan dibatasi pada format CSV yang didukung aplikasi.
- Perubahan status kritikal harus mengikuti alur dan permission yang telah ditentukan.
- Sistem tidak mencakup pembayaran online, integrasi perbankan, atau integrasi sistem akuntansi eksternal.
- Penghapusan data harus memperhatikan integritas transaksi dan riwayat yang telah tercatat.
- Ukuran, tipe, dan penyimpanan berkas unggahan harus mengikuti konfigurasi aplikasi.

### 2.5 Asumsi dan Ketergantungan

- Pengguna telah memiliki akun, kredensial, dan role yang sesuai dengan tugasnya.
- Data master, seperti laboratorium, ruangan, fakultas, program studi, dan aset, telah tersedia atau dapat dikelola administrator.
- Server web, PHP, basis data, dan penyimpanan berkas telah terpasang serta dikonfigurasi dengan benar.
- Koneksi jaringan tersedia antara pengguna, server aplikasi, dan basis data.
- CodeIgniter 4, CodeIgniter Shield, dan dependensi Composer tetap kompatibel dengan lingkungan penerapan.
- Pengguna bertanggung jawab memasukkan data dengan benar dan tidak membagikan kredensialnya.
- Penanggung jawab laboratorium akan meninjau dan memutuskan proposal sesuai prosedur organisasi.
- Waktu server, waktu operasional, dan zona waktu sistem dikonfigurasi secara konsisten.

## 3. Kebutuhan Pengguna

### 3.1 Autentikasi dan Akun

1. Pengguna dapat masuk menggunakan kredensial yang terdaftar.
2. Pengguna dapat keluar dari sesi aplikasi.
3. Pendaftaran dibatasi pada domain email yang dikonfigurasi oleh sistem.
4. Pengguna dapat memperbarui profil, termasuk identitas, nomor telepon, program studi, foto, dan password sesuai kebijakan sistem.
5. Sistem harus menolak akses protected route bagi pengguna yang belum login.

### 3.2 Manajemen Master Data

1. Administrator berwenang mengelola pengguna, role, ruangan, laboratorium, aset, penugasan laboran, fakultas, dan program studi.
2. Data referensi wajib memiliki nilai/status yang valid.
3. Penghapusan data harus dicegah atau ditangani secara aman apabila data masih digunakan oleh transaksi lain.
4. Pencarian, filter, dan paginasi tersedia pada daftar data yang mendukung volume besar.

### 3.3 Peminjaman

1. User dapat membuat proposal peminjaman laboratorium atau aset.
2. Proposal harus berisi identitas pemohon, kegiatan, waktu penggunaan, ruang lingkup layanan, dan pernyataan persetujuan.
3. Laboran atau kepala laboratorium dapat menyetujui atau menolak proposal sesuai alur dan hak akses.
4. Sistem mencatat riwayat perubahan status proposal.
5. Laboran dapat melengkapi status pengambilan dan pengembalian aset.
6. Proposal yang selesai tidak dapat diedit sebagai proposal aktif.

### 3.4 BHP

1. Laboran dapat membuat pengajuan BHP pada periode yang aktif.
2. Pengajuan memuat daftar barang, spesifikasi, jumlah, satuan, harga, total, vendor, dan tautan toko online.
3. Kepala laboratorium dapat meninjau, menyetujui, meminta revisi, atau menolak pengajuan.
4. Kepala laboratorium dapat mencatat status pencairan anggaran dan tanggal cair.
5. Laboran dapat mengunggah eviden belanja dan pembelian.
6. Kepala laboratorium dapat memverifikasi eviden dan mencatat biaya realisasi.
7. Sistem menyimpan riwayat status dan audit tindakan administratif.

### 3.5 Notifikasi dan Pelaporan

1. Sistem menampilkan daftar notifikasi kepada pengguna.
2. Pengguna dapat menandai notifikasi sebagai dibaca atau menghapusnya.
3. Sistem menyediakan dashboard berdasarkan role dan hak akses.
4. Sistem menyediakan laporan peminjaman laboratorium, peminjaman aset, dan BHP.
5. Laporan dapat difilter dan diekspor ke CSV sesuai permission.

## 4. Persyaratan Fungsional

Kode persyaratan menggunakan format `RF-ID`.

### 4.1 Autentikasi dan Autorisasi

| ID | Persyaratan |
|---|---|
| RF-AUTH-01 | Sistem harus menyediakan halaman login dan logout. |
| RF-AUTH-02 | Sistem harus membatasi akses halaman internal menggunakan filter sesi. |
| RF-AUTH-03 | Sistem harus menerapkan permission pada setiap route sensitif. |
| RF-AUTH-04 | Sistem harus mendukung lima role bawaan: superadmin, kepala_lab, laboran, asisten_lab, dan user. |
| RF-AUTH-05 | Sistem harus memungkinkan pengguna berpindah antar role yang memang dimiliki. |
| RF-AUTH-06 | Sistem harus mendukung konfigurasi role default bagi pengguna baru. |

### 4.2 Profil, Notifikasi, dan Dashboard

| ID | Persyaratan |
|---|---|
| RF-DASH-01 | Dashboard harus menampilkan ringkasan yang disesuaikan dengan role pengguna. |
| RF-DASH-02 | Pengguna harus dapat melihat dan memperbarui profil sendiri. |
| RF-NOTIF-01 | Sistem harus menampilkan notifikasi milik pengguna yang login. |
| RF-NOTIF-02 | Pengguna harus dapat menandai satu notifikasi atau seluruh notifikasi sebagai dibaca. |
| RF-NOTIF-03 | Pengguna harus dapat menghapus notifikasi. |

### 4.3 Manajemen Pengguna dan Organisasi

| ID | Persyaratan |
|---|---|
| RF-ADM-01 | Sistem harus menyediakan daftar, tambah, edit, hapus, dan penugasan role pengguna. |
| RF-ADM-02 | Sistem harus menyediakan CRUD ruangan. |
| RF-ADM-03 | Sistem harus menyediakan CRUD laboratorium. |
| RF-ADM-04 | Sistem harus menyediakan CRUD fakultas dan program studi. |
| RF-ADM-05 | Sistem harus menyediakan penugasan laboran ke laboratorium. |
| RF-ADM-06 | Sistem harus menyediakan pengaturan umum, branding, tampilan, autentikasi, pendaftaran, dan email. |

### 4.4 Manajemen Aset

| ID | Persyaratan |
|---|---|
| RF-ASSET-01 | Sistem harus menyediakan daftar aset beserta filter dan pencarian. |
| RF-ASSET-02 | Sistem harus mendukung pembuatan, perubahan, penghapusan, dan ekspor data aset. |
| RF-ASSET-03 | Sistem harus mendukung pembuatan aset satu per satu dan secara massal dari CSV. |
| RF-ASSET-04 | Sistem harus menyediakan template CSV untuk impor aset. |
| RF-ASSET-05 | Sistem harus menyediakan pencetakan label aset beserta QR Code. |
| RF-ASSET-06 | Sistem harus menyimpan status aset dan menentukan apakah aset dapat dipinjam. |

### 4.5 Peminjaman Laboratorium

| ID | Persyaratan |
|---|---|
| RF-LLOAN-01 | Pengguna berhak dapat membuat proposal peminjaman laboratorium. |
| RF-LLOAN-02 | Sistem harus memvalidasi identitas, kontak, waktu kegiatan, laboratorium, dan ruangan. |
| RF-LLOAN-03 | Sistem harus mendukung status: draft, submitted, laboran_approved, rejected, approved, cancelled, dan completed. |
| RF-LLOAN-04 | Laboran/kepala laboratorium dapat menyetujui atau menolak proposal. |
| RF-LLOAN-05 | Sistem harus menyimpan riwayat status beserta pengguna dan waktu perubahan. |
| RF-LLOAN-06 | Sistem harus mendukung penyelesaian peminjaman oleh pengguna berwenang. |
| RF-LLOAN-07 | Sistem harus mendukung pembatalan dan penghapusan proposal sesuai kondisi dan permission. |
| RF-LLOAN-08 | Sistem harus menyediakan laporan dan ekspor CSV peminjaman laboratorium. |

### 4.6 Peminjaman Aset

| ID | Persyaratan |
|---|---|
| RF-ALOAN-01 | Pengguna berhak dapat membuat proposal peminjaman aset. |
| RF-ALOAN-02 | Sistem harus mendukung penambahan dan penghapusan aset pada proposal. |
| RF-ALOAN-03 | Sistem harus memvalidasi ketersediaan aset pada periode yang diajukan. |
| RF-ALOAN-04 | Sistem harus mendukung status draft, submitted, laboran_approved, rejected, approved, cancelled, dan completed. |
| RF-ALOAN-05 | Sistem harus mendukung persetujuan dan penolakan oleh petugas berwenang. |
| RF-ALOAN-06 | Sistem harus mencatat status pengambilan aset. |
| RF-ALOAN-07 | Sistem harus mencatat kondisi dan status pengembalian aset beserta waktu dan catatan. |
| RF-ALOAN-08 | Sistem harus menyimpan riwayat status dan menyediakan laporan peminjaman aset. |

### 4.7 Pengajuan BHP

| ID | Persyaratan |
|---|---|
| RF-BHP-01 | Sistem harus mendukung periode pengajuan BHP beserta tanggal mulai dan selesai. |
| RF-BHP-02 | Laboran dapat membuat pengajuan BHP untuk laboratorium yang ditugaskan. |
| RF-BHP-03 | Pengajuan harus memiliki estimasi grand total berdasarkan item yang ditambahkan. |
| RF-BHP-04 | Sistem harus mendukung lifecycle BHP, termasuk draft, submitted, approved/review, revise, disburse, purchase, evidence, verify, reject, dan completed sesuai implementasi. |
| RF-BHP-05 | Kepala laboratorium dapat menyetujui, merevisi, atau menolak pengajuan beserta catatan. |
| RF-BHP-06 | Sistem dapat mencatat dana cair, tanggal cair, tanggal belanja, biaya realisasi, dan catatan pembelian. |
| RF-BHP-07 | Sistem harus mendukung pengunggahan, pengunduhan, dan penghapusan eviden BHP sesuai permission. |
| RF-BHP-08 | Sistem harus mendukung verifikasi eviden dan pencatatan hasil verifikasi. |
| RF-BHP-09 | Sistem harus menyimpan riwayat status, override item, dan audit log tindakan administratif. |
| RF-BHP-10 | Sistem harus menyediakan laporan dan ekspor BHP per program studi. |

## 5. Siklus Status

### 5.1 Peminjaman Laboratorium dan Aset

Urutan status umum:

`draft → submitted → laboran_approved → approved → completed`

Status alternatif:

- `rejected`: proposal ditolak.
- `cancelled`: proposal dibatalkan oleh pemohon atau petugas berwenang.

Setiap perubahan status harus mencatat status asal, status tujuan, pelaku, catatan, dan waktu perubahan.

### 5.2 BHP

Sistem menyimpan status pengajuan BHP dalam bentuk teks pada entitas pengajuan. Status utama mencakup draft, pengajuan/submit, tinjauan, persetujuan atau revisi, pencairan, pembelian, eviden, verifikasi, serta penolakan atau penyelesaian sesuai alur yang dikonfigurasi. Perubahan status, revisi, penolakan, dan pencairan harus disertai catatan yang relevan.

## 6. Persyaratan Data

### 6.1 Entitas Utama

- Pengguna dan kredensial autentikasi.
- Role dan permission.
- Fakultas dan program studi.
- Ruangan dan laboratorium.
- Penugasan laboran pada laboratorium.
- Aset beserta status, foto, dan informasi pembelian.
- Proposal peminjaman laboratorium beserta item dan riwayat status.
- Proposal peminjaman aset beserta item, status pengambilan, dan pengembalian.
- Periode, pengajuan, item, eviden, status history, dan audit BHP.
- Notifikasi pengguna.

### 6.2 Aturan Integritas

- Identitas proposal, aset, laboratorium, dan pengguna harus konsisten antar modul.
- Penghapusan referensi utama harus memakai relasi dan soft delete yang sesuai agar riwayat tidak hilang.
- Pengaju tidak boleh mengubah atau mengakses proposal milik pengguna lain.
- Penyimpanan transaksi status wajib mencegah perubahan berulang yang tidak sah.
- Nilai moneter, jumlah, stok kebutuhan, dan total harus menggunakan tipe numerik yang tepat.

## 7. Persyaratan Antarmuka Eksternal

### 7.1 Antarmuka Pengguna

- Menggunakan desain responsif yang dapat diakses desktop dan perangkat seluler.
- Menggunakan bahasa Indonesia pada label utama.
- Menampilkan pesan sukses, kesalahan validasi, dan pesan otorisasi.
- Menyediakan daftar, form, modal atau halaman detail sesuai pola aplikasi.
- Menggunakan komponen Stisla yang telah disesuaikan.

### 7.2 Antarmuka Perangkat Lunak

- Sistem menggunakan koneksi MySQL/MariaDB melalui CodeIgniter Database.
- Sistem menggunakan Shield untuk autentikasi dan otorisasi.
- Sistem dapat mengirim email untuk pengujian dan fungsi konfigurasi yang telah disiapkan.
- Sistem menghasilkan berkas CSV dan file cetak label QR.

### 7.3 Antarmuka Berkas

- Format impor aset adalah CSV UTF-8 dengan ukuran maksimum yang ditetapkan konfigurasi.
- Ekspor laporan harus menghasilkan file berformat CSV.
- Eviden BHP harus memiliki nama asli, tipe file, pemilik, waktu unggah, dan lokasi penyimpanan.

## 8. Persyaratan Nonfungsional

### 8.1 Keamanan

| ID | Persyaratan |
|---|---|
| RNF-SEC-01 | Password harus disimpan dengan mekanisme hash Shield. |
| RNF-SEC-02 | Semua data transaksi harus diproteksi dengan sesi dan permission. |
| RNF-SEC-03 | Data setiap pengguna harus dibatasi berdasarkan kepemilikan atau role. |
| RNF-SEC-04 | Sistem harus memvalidasi input untuk mencegah query berbahaya, XSS, dan unggahan berbahaya. |
| RNF-SEC-05 | CSRF harus diaktifkan pada form perubahan data. |
| RNF-SEC-06 | Aktivitas administrasi dan perubahan status kritikal sebaiknya dicatat dalam log/audit. |

### 8.2 Performa

| ID | Persyaratan |
|---|---|
| RNF-PERF-01 | Halaman daftar utama harus dapat ditampilkan dalam waktu normal pada beban operasional. |
| RNF-PERF-02 | Sistem harus menggunakan paginasi pada daftar berjumlah besar. |
| RNF-PERF-03 | Ekspor data harus memproses hasil sesuai filter pengguna tanpa memuat halaman secara berlebihan. |

### 8.3 Ketersediaan dan Keandalan

| ID | Persyaratan |
|---|---|
| RNF-REL-01 | Sistem harus menggunakan soft delete pada entitas yang membutuhkan riwayat. |
| RNF-REL-02 | Tindakan status kritikal harus menggunakan validasi kondisi dan transaksi basis data bila diperlukan. |
| RNF-REL-03 | Sistem harus menampilkan pesan yang mudah dipahami saat data gagal diproses. |

### 8.4 Usability dan Pemeliharaan

| ID | Persyaratan |
|---|---|
| RNF-USAB-01 | Navigasi harus didasarkan pada role dan permission pengguna. |
| RNF-USAB-02 | Pesan validasi harus ditempatkan dekat field yang bermasalah. |
| RNF-USAB-03 | Kode dan struktur aplikasi mengikuti pola MVC CodeIgniter 4. |
| RNF-USAB-04 | Migrasi basis data harus tersedia dan dapat dijalankan berulang tanpa merusak data yang sudah ada. |

## 9. Ketentuan Penerimaan

Pengujian penerimaan minimum meliputi:

1. Pengguna dapat login, logout, memperbarui profil, dan melihat halaman sesuai role.
2. Hak akses route dan menu tidak dapat dilampaui oleh role yang tidak berwenang.
3. Master data dapat ditambah, ditampilkan, diperbarui, dan dihapus sesuai permission.
4. Impor dan ekspor aset dapat menghasilkan data yang valid.
5. Proposal peminjaman laboratorium dan aset dapat melewati alur status yang ditentukan.
6. Peminjaman aset mencatat pengambilan dan pengembalian.
7. Pengajuan BHP dapat dibuat, ditinjau, direvisi/ditolak/disetujui, dicairkan, dilengkapi eviden, dan diverifikasi.
8. Riwayat status dan audit tercatat untuk perubahan kritikal.
9. Laporan dan ekspor CSV dapat disaring dan diunduh.
10. Sistem menolak input tidak valid dan menampilkan pesan yang sesuai.

## 10. Lampiran

### 10.1 Daftar Modul Utama

- Dashboard
- Profil
- Notifikasi
- Pengguna
- Role dan permission
- Ruangan
- Laboratorium
- Penugasan laboran
- Fakultas
- Program studi
- Aset
- Peminjaman laboratorium
- Peminjaman aset
- Laporan peminjaman
- BHP dan periode
- Eviden BHP
- Pengaturan sistem

### 10.2 Contoh Alur Peminjaman

1. User membuat proposal dengan identitas dan jadwal kegiatan.
2. User menambahkan laboratorium atau aset yang dibutuhkan.
3. User mengirim proposal dan status menjadi `submitted`.
4. Laboran melakukan peninjauan dan persetujuan tahap awal.
5. Kepala laboratorium atau petugas berwenang memberikan persetujuan akhir.
6. Petugas mencatat pengambilan aset, jika berlaku.
7. Petugas mencatat pengembalian aset, jika berlaku.
8. Proposal ditandai `completed` setelah seluruh proses berakhir.

### 10.3 Contoh Alur BHP

1. Laboran membuat pengajuan dalam periode aktif.
2. Laboran menambahkan item, estimasi harga, vendor, dan tautan produk.
3. Pengajuan disimpan sebagai draft lalu dikirim.
4. Kepala laboratorium meninjau dan menyetujui, meminta revisi, atau menolak.
5. Anggaran dicatat sebagai cair beserta nominal dan tanggal.
6. Laboran mengunggah eviden pembelian.
7. Kepala laboratorium memverifikasi eviden dan mencatat biaya realisasi.
8. Pengajuan ditutup sebagai selesai atau ditolak sesuai hasil verifikasi.
