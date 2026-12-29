[readme.md](https://github.com/user-attachments/files/36961187/readme.md)
# 📋 Sistem Absensi & Payroll

![Versi](https://img.shields.io/badge/Versi-2.1-blue) ![Status](https://img.shields.io/badge/Status-Production%20%2F%20Active%20Development-success) ![Backend](https://img.shields.io/badge/Backend-Google%20Apps%20Script-4285F4?logo=google&logoColor=white) ![Database](https://img.shields.io/badge/Database-Google%20Sheets-34A853?logo=google-sheets&logoColor=white) ![Notifikasi](https://img.shields.io/badge/Notifikasi-Telegram%20Bot%20API-26A5E4?logo=telegram&logoColor=white)

> **Aplikasi Absensi Karyawan ini dikembangkan oleh Karsa Utama Karya bersama Zhafira Berkah Abadi.**

Sistem berbasis web *mobile-first* yang dirancang untuk mencatat kehadiran pegawai menggunakan kamera *selfie* dan validasi GPS, mengelola jadwal rotasi *shift* serta otorisasi lembur, menghitung rekap *payroll* otomatis, hingga mencetak laporan dan slip gaji.

**Update Terakhir:** 29 Desember 2026

---

## 🏗️ Arsitektur & Teknologi

* **Frontend:** GitHub Pages (HTML5, Tailwind CSS, JavaScript)
* **Backend:** Google Apps Script (Web App API)
* **Database:** Google Sheets
* **Penyimpanan File:** Google Drive (Foto Absensi & Foto KTP)
* **Notifikasi Real-Time:** Telegram Bot API

### Standar Format Antarmuka

* **Identitas Usaha:** Dinamis dari sheet `Settings` (`COMPANY_NAME`, `COMPANY_ADDRESS`, `COMPANY_PHONE`, `COMPANY_LOGO_URL`).
* **Format Tanggal & Waktu:** `dd-MM-yyyy`, 24 jam (`HH:mm` / `HH:mm:ss`), zona waktu `Asia/Jakarta` (WIB).
* **Format Mata Uang:** Rupiah dengan pemisah ribuan titik (contoh: `Rp 150.000`).
* **Format Nomor HP:** Disimpan sebagai *Plain Text* (`@` / diawali `'`) agar angka `0` di depan tetap utuh.

---

## 📂 Struktur File & Modul Kode

| File | Peran & Tanggung Jawab Utama |
| :--- | :--- |
| `00_SetupDB.gs` | Inisialisasi otomatis 7 sheet (`Settings`, `Profil_Absen`, `Pegawai`, `Jadwal`, `Absensi`, `Payroll_Tracking`, `Log_Aktivitas`) + data awal. |
| `01_MainAPI.gs` | Routing `doGet`/`doPost`, autentikasi SHA-256, validasi GPS (Haversine), aturan potongan `0.5` hari, otorisasi lembur (`[LEMBUR_OK]`), wajib catatan `SELESAI_LEMBUR`, estimasi gaji berjalan, dan endpoint matriks kehadiran (`getRekapJadwalMatriks`). |
| `02_Telegram.gs` | Pengiriman notifikasi absensi *real-time* ke Telegram berupa **foto selfie** (`sendPhoto` via `photoBlob`), caption detail + tautan Google Maps, serta **pin peta lokasi** (`sendLocation`). |
| `03_Jadwal.gs` | *Auto-generate* jadwal rotasi *shift* dan pembaruan jadwal / tukar *shift* oleh Admin. |
| `04_Payroll.gs` | Kalkulasi *payroll* bobot hadir `1` / `0.5` hari, jam lembur, tracking status bayar (`LUNAS`/`BELUM_BAYAR`), metode bayar (`TRANSFER`/`TUNAI`), serta filter berdasarkan mode (`PERIODE`/`PEGAWAI`), bulan/tahun, dan rentang tanggal. |
| `05_MasterData.gs` | CRUD Profil Absen (koordinat, radius meter, toleransi telat) dan Data Pegawai (termasuk upload foto KTP ke Google Drive). |
| `index.html` | Aplikasi sisi pegawai: login nomor HP, wajib ganti password awal, kamera selfie depan, GPS live, kartu **Estimasi Gaji Bulan Ini**, penguncian tombol lembur tanpa otorisasi Admin, dan validasi catatan wajib saat selesai lembur. |
| `admin.html` | Dashboard Admin/Owner: ringkasan *payroll*, master data profil & pegawai, manajemen jadwal/rotasi & tag `[LEMBUR_OK]`, tab Payroll lengkap (Cari, Tampilkan Modal, Filter, Print/Cetak Laporan & Slip), dan **Matriks Kehadiran & Lembur**. |

---

## 🗄️ Struktur Database (Google Sheets)

1. **`Settings`** — Konfigurasi identitas usaha, ID folder Google Drive, `TELEGRAM_BOT_TOKEN`, dan `TELEGRAM_CHAT_ID`.
2. **`Profil_Absen`** — Master lokasi & *shift* (`id_profil`, `nama_divisi`, `jam_masuk`, `jam_pulang`, `latitude`, `longitude`, `radius_meter`, `toleransi_telat`).
3. **`Pegawai`** — Master karyawan (`id_pegawai`, `nik_ktp`, `nama_lengkap`, `no_hp`, `password_hash`, `wajib_ganti_pw`, `role`, `id_profil_default`, `skema_payroll`, `gaji_pokok`, `tarif_lembur`, `url_foto_ktp`, `status_aktif`).
4. **`Jadwal`** — Jadwal kerja harian (`id_jadwal`, `tanggal`, `id_pegawai`, `nama_pegawai`, `id_profil`, `status_jadwal`, `diubah_oleh`, `catatan`).
5. **`Absensi`** — Log transaksi absen (`id_absen`, `timestamp`, `tanggal`, `jam`, `id_pegawai`, `nama_pegawai`, `id_profil`, `jenis_absen`, `latitude`, `longitude`, `jarak_meter`, `url_foto`, `status_validasi`, `telat_menit`, `estimasi_upah`, `catatan`).
6. **`Payroll_Tracking`** — Rekap & status pembayaran (`id_payroll`, `periode_label`, `tgl_mulai`, `tgl_selesai`, `id_pegawai`, `nama_pegawai`, `skema_payroll`, `total_hadir`, `total_jam_lembur`, `total_gaji`, `metode_bayar`, `status_bayar`, `tgl_bayar`, `catatan`).
7. **`Log_Aktivitas`** — Audit trail login, perubahan password, absensi, perubahan jadwal, *generate payroll*, dan pelunasan.

---

## ✨ Fitur Utama & Aturan Bisnis

### A. Absensi, GPS & Selfie (`index.html` + `01_MainAPI.gs` + `02_Telegram.gs`)

* **Validasi Jadwal & Lokasi:** Pegawai hanya dapat melakukan absen jika memiliki jadwal `MASUK` atau `TUKAR_SHIFT` hari itu dan berada dalam batas `radius_meter` dari koordinat `Profil_Absen`.
* **Aturan Potongan `0.5` Hari:**
  * `MASUK` melebihi `toleransi_telat` → status **`TELAT`** → bobot hari tersebut dihitung **`0.5` hari**.
  * `PULANG` sebelum `jam_pulang` → status **`PULANG_CEPAT`** → bobot hari tersebut dihitung **`0.5` hari**.
* **Estimasi Gaji Bulan Ini:** Kartu khusus di halaman pegawai menampilkan akumulasi hadir (hari), total jam lembur, dan estimasi total gaji berjalan untuk bulan aktif.
* **Notifikasi Telegram Lengkap:** Setiap absen sukses otomatis mengirim 2 pesan berurutan ke Telegram owner/admin:
  1. **Foto selfie** (`photoBlob`) beserta caption nama, divisi, waktu, status, jarak GPS, catatan, dan tautan **Google Maps**.
  2. **Pin lokasi peta** (`sendLocation`) sesuai koordinat saat foto diambil.

### B. Otorisasi & Catatan Lembur

* **Kontrol Akses Lembur:** Hanya Admin/Owner yang berwenang memberi izin lembur dengan menambahkan tag **`[LEMBUR_OK]`** pada kolom `catatan` di sheet/menu **Jadwal & Rotasi**.
* **Penguncian Otomatis:** Jika jadwal pegawai hari tersebut tidak memiliki tag `[LEMBUR_OK]`, tombol **`MULAI LEMBUR`** dan **`SELESAI LEMBUR`** di `index.html` otomatis nonaktif (*disabled*) dan permintaan ke backend akan ditolak.
* **Catatan Wajib Pekerjaan:** Saat menekan **`SELESAI LEMBUR`**, pegawai **wajib** mengisi keterangan pekerjaan yang dikerjakan di kolom catatan.

### C. Manajemen Payroll, Preview Modal & Cetak (`admin.html` + `04_Payroll.gs`)

* **Hitung & Generate Payroll:**
  * **Generate Rekap:** Menghitung ulang gaji seluruh pegawai aktif sesuai skema (`HARIAN`, `MINGGUAN`, `BULANAN`) dalam rentang tanggal yang dipilih dan mencegah duplikasi periode + pegawai.
  * **Cari Sesuai Tanggal:** Memfilter daftar *payroll* sesuai rentang **Tanggal Mulai** hingga batas maksimal **Tanggal Selesai**.
  * **Tampilkan Ringkasan (Modal):** Membuka jendela modal berisi tabel seluruh baris *payroll* dari hasil pencarian/filter beserta **`SUM` total nominal yang harus dibayarkan**.
* **Daftar Tracking & Pencetakan:**
  * Filter terpadu: **Mode Pencarian (`Cari Periode` / `Cari Nama Pegawai`)** + **Kata kunci** + **Bulan & Tahun (`MM-yyyy`)** + **Status (`BELUM_BAYAR` / `LUNAS`)** + **Skema**.
  * **Print / Cetak Dinamis:**
    * Jika mencari berdasarkan **Periode** → mencetak **Laporan Gaji Karyawan** seluruh pegawai pada periode tersebut beserta total yang harus dibayarkan.
    * Jika mencari berdasarkan **Nama Pegawai** → mencetak **Slip Gaji Pegawai** perorangan.
    * Kolom cetak: `Periode`, `Nama Pegawai`, `Kehadiran`, `Lembur (Jam)`, `Total Gaji`, ditambah baris `TOTAL YANG HARUS DIBAYARKAN` di bagian bawah tabel.

### D. Matriks Kehadiran & Jam Lembur Periode

* Tersedia tombol **Lihat Matriks Hadir & Lembur** di tab Payroll untuk menampilkan rekap grid per pegawai dan per tanggal dalam rentang periode terpilih.
* Setiap tanggal dibagi menjadi 2 sub-kolom:
  * **Hadir:** **`✓`** jika hadir penuh, **`1/2`** jika terlambat/pulang cepat, atau **`-`** jika tidak ada kehadiran.
  * **Lembur:** Menampilkan rentang jam **`HH:mm-HH:mm`** (mulai lembur s/d selesai lembur), dengan tooltip catatan pekerjaan lembur.

---

## 🗺️ Roadmap Pengembangan (Fase 2)

* Pengiriman otomatis Slip Gaji (teks/PDF) melalui **WhatsApp (Wablas API)** atau Email.
* Notifikasi pengingat otomatis via Wablas untuk pegawai yang belum melakukan *clock-in*.
* Alur pengajuan dan persetujuan **Cuti / Izin** terintegrasi langsung dengan **Bot Telegram**.

---

## 👥 Tim Pengembang

Aplikasi Absensi Karyawan ini dikembangkan oleh:

* **Karsa Utama Karya**
* [**Mbah-Noto**](https://github.com/mbah-noto)

---

## 📄 Lisensi

Hak Cipta © 2026 **Karsa Utama Karya & Zhafira Berkah Abadi**.\
Seluruh hak dilindungi. Penggunaan, modifikasi, dan distribusi sistem ini tunduk pada kesepakatan internal antara pihak pengembang dan **Zhafira Berkah Abadi**.
