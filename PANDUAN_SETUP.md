# PANDUAN SETUP — SiPinjamLab (Sistem Peminjaman Alat Laboratorium)

Panduan ini berisi langkah-langkah agar project NetBeans ini bisa
berjalan dan terkoneksi ke database MySQL (XAMPP) di komputer Anda.

---

## 1. Persiapan XAMPP & Database

1. Buka **XAMPP Control Panel**, jalankan service **Apache** dan **MySQL**.
2. Buka browser, akses `http://localhost/phpmyadmin`.
3. Klik tab **Import**, pilih file `database/db_sipinjamlab.sql`.
4. Klik **Go / Kirim**.

> **Penting:** file SQL ini membuat 2 buah **TRIGGER** dan 1 buah
> **EVENT** (lihat dokumentasi `dokumentasi/ERD_dan_Rancangan_Database.md`
> poin 4c-4d untuk fungsinya). Jika phpMyAdmin Anda menampilkan error
> terkait `DELIMITER`, gunakan tab **SQL** dan paste seluruh isi file
> secara langsung (bukan lewat fitur Import file), karena beberapa
> versi phpMyAdmin menangani `DELIMITER` lebih baik lewat cara ini.

---

## 2. Menambahkan Library ke Project NetBeans

Project ini butuh **DUA** library eksternal: MySQL Connector/J dan
ZXing (untuk fitur QR Code).

### a. MySQL Connector/J
1. Download dari `https://dev.mysql.com/downloads/connector/j/`
   (pilih **Platform Independent**), extract, ambil file `.jar`.
2. Di NetBeans: klik kanan **Libraries** pada project SiPinjamLab →
   **Add JAR/Folder** → pilih `mysql-connector-j-8.x.x.jar`.

### b. ZXing (QR Code Generator)
ZXing terdiri dari 2 jar yang saling bergantung: `core` dan `javase`.
1. Download kedua file ini dari Maven Central:
   - `https://repo1.maven.org/maven2/com/google/zxing/core/3.5.3/core-3.5.3.jar`
   - `https://repo1.maven.org/maven2/com/google/zxing/javase/3.5.3/javase-3.5.3.jar`
2. Di NetBeans: klik kanan **Libraries** → **Add JAR/Folder** →
   pilih KEDUA file jar tersebut (boleh dua kali proses Add JAR/Folder
   terpisah, atau pilih dua file sekaligus jika browser file
   mendukung multi-select).

> Folder `lib/` di dalam project ini sudah disiapkan kosong — Anda
> bisa taruh ketiga file jar (`mysql-connector-j`, `core`, `javase`)
> di sana, lalu tambahkan lewat **Add JAR/Folder** seperti di atas.

> **Jika QR Code tidak penting bagi Anda** dan ingin lebih cepat
> setup: aplikasi tetap berjalan normal tanpa ZXing, HANYA fitur
> "Tampilkan QR Code" di menu Riwayat Saya (mahasiswa) yang akan
> menunjukkan pesan error di dalam dialog (bukan crash seluruh
> aplikasi) — lihat penanganannya di `QrCodeDialog.java`.

---

## 3. Mengatur Koneksi Database

Buka `src/sipinjamlab/util/KoneksiDatabase.java`, sesuaikan jika perlu:
```java
private static final String HOST = "localhost";
private static final String PORT = "3306";
private static final String DB_NAME = "db_sipinjamlab";
private static final String USER = "root";
private static final String PASSWORD = ""; // kosong, default XAMPP
```

---

## 4. Menjalankan Project

1. Pastikan Apache & MySQL XAMPP sudah **running**.
2. Klik kanan project **SiPinjamLab** → **Clean and Build**.
3. Klik **Run** (F6).
4. Login dengan salah satu akun demo berikut:

| Role        | Username   | Password     | Keterangan                          |
|-------------|------------|---------------|--------------------------------------|
| Admin Lab   | admin      | admin123      | Akses penuh, kelola pengguna & kategori |
| Dosen       | dosen1     | dosen123      | Approval tahap 2 untuk alat sensitif |
| Asisten Lab | asisten1   | asisten123    | Validasi tahap 1, proses pengembalian |
| Mahasiswa   | mhs1       | mhs123        | Ajukan & lihat riwayat peminjaman   |
| Mahasiswa   | mhs2       | mhs123        | Akun mahasiswa kedua untuk simulasi |

---

## 5. Struktur Menu per Role

| Role        | Menu yang Tampil                                              |
|-------------|------------------------------------------------------------------|
| Mahasiswa   | Dashboard, Ajukan Peminjaman, Riwayat Saya, Laporan             |
| Asisten Lab | Dashboard, Validasi Pengajuan, Proses Pengembalian, Semua Peminjaman, Data Alat, Laporan |
| Dosen       | Dashboard, Approval Alat Sensitif, Semua Peminjaman, Data Alat, Laporan |
| Admin Lab   | Dashboard, Semua Peminjaman, Data Alat, Kategori Alat, Laporan, Manajemen Pengguna |

---

## 6. Alur Bisnis Singkat (State Machine)

```
Diajukan
   |  (asisten validasi)
   v
DivalidasiAsisten -- alat butuh approval dosen? --
   |  tidak                                       | ya
   v                                               v
Disetujui  <----------------------------  MenungguApprovalDosen
   |  (dosen approve)                              |
   |  (mahasiswa ambil alat fisik)                 |
   v
Dipinjam ----(lewat tgl rencana)----> Terlambat
   |                                       |
   +------------- (dikembalikan) ----------+
                       v
                 Dikembalikan

Di status manapun sebelum "Disetujui", asisten/dosen
bisa menolak -> status "Ditolak" (final, tidak bisa diubah lagi).
```

Detail lengkap & alasan desain setiap keputusan ada di
`dokumentasi/ERD_dan_Rancangan_Database.md`.

---

## 7. Catatan Teknis Penting

- **Java version**: project diset target Java 11 supaya kompatibel
  dengan instalasi JDK yang lebih lama. Semua kode sudah disesuaikan
  untuk tidak memakai fitur Java 16+ (mis. `Stream.toList()` diganti
  `collect(Collectors.toList())`).
- **Transaction & rollback**: setiap perubahan status peminjaman yang
  melibatkan perubahan stok (validasi, approval, pengembalian)
  dibungkus JDBC Transaction (`conn.setAutoCommit(false)` +
  `commit()`/`rollback()`), supaya kalau terjadi error di tengah
  proses, data tidak menjadi tidak konsisten.
- **Trigger & Event MySQL**: lihat poin 4c dan 4d di
  `ERD_dan_Rancangan_Database.md` untuk pertimbangan defense-in-depth
  yang diterapkan di level database, bukan hanya di kode Java.
- Untuk skenario pengujian manual yang sudah dirancang (termasuk
  simulasi race condition stok), lihat `dokumentasi/Skenario_Pengujian.md`.

Selamat mengerjakan tugas! 🧪
