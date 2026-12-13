# 🕌 Sistem Jadwal Khatib Jumat 2027 — DKM Maybank Indonesia

Aplikasi web responsif (*mobile-first*) untuk pengelolaan jadwal Khatib Jumat tahun 2027 di lingkungan **DKM Maybank Indonesia** (Gedung Sentral Senayan 3, Lt. 28), terhubung secara *real-time* dengan Google Sheets melalui Google Apps Script Web App API.

---

## ✨ Fitur Utama

### 1. 📊 Dashboard Utama
- **Ringkasan Statistik Interaktif:**
  - 🔴 **Merah (`≤ H-2 Pekan` / `≤ 14 hari`):** Jadwal kosong yang sudah mendesak.
  - 🟡 **Kuning (`≤ H-1 Bulan` / `15–30 hari`):** Jadwal kosong yang perlu perhatian.
  - ⚪ **Kosong Tersisa 2027:** Total jadwal tersedia untuk ditawarkan (di luar hari libur).
  - 🟢 **Terkonfirmasi / Terjadwal:** Total jadwal yang sudah memiliki khatib.
- **Filter & Pencarian Cepat:** Mode *Belum Terisi (Default)* atau *Semua Jadwal 2027*, filter per Bulan, filter Status, dan kolom pencarian.
- **Penanda Hari Libur:** Tanggal libur nasional / cuti bersama (`isLibur === true`) ditandai khusus berwarna **Dark Gray** dengan label *Libur Nasional / Cuti Bersama*.
- **Edit / Isi Jadwal:** Pilihan *hybrid* (pilih dari `daftarKhatib` atau ketik manual) untuk *Nama Khatib* (otomatis mengisi *No WA Khatib*) dan *Khatib Cadangan*, serta pilihan cepat 4 pengurus untuk *Pembaca Maklumat*.

### 2. 📨 Hubungi Khatib (Alur Cepat 3 Langkah)
Menu khusus pengurus untuk mengundang Ustadz/Khatib mengisi jadwal yang masih kosong:
1. **Pilih Khatib:** Cari dari `daftarKhatib` (menampilkan nomor WA / catatan koordinasi) atau input manual untuk khatib baru.
2. **Pilih Tanggal Kosong:** Checklist tanggal tersedia urut dari yang terdekat (otomatis mengecualikan hari libur, serta otomatis mencentang hingga 4 tanggal terdekat secara default).
3. **Preview & Kirim Undangan WhatsApp:** Menghasilkan draf pesan undangan resmi DKM Maybank Indonesia (dilengkapi opsi *Sertakan Tanggal Hijriyah*), tombol **Kirim via WhatsApp** (normalisasi otomatis `08...` → `628...`), dan tombol **Salin Draf Pesan**.

### 3. 🕒 Riwayat Log
- Menampilkan hingga **20 aktivitas terbaru** (pembaruan jadwal maupun pencatatan saat pengurus mengklik **Salin Draf Pesan** atau **Kirim via WhatsApp** agar tidak terjadi duplikasi menghubungi Ustadz yang sama).
- Dilengkapi filter berdasarkan **Jenis Aktivitas** (*Menghubungi Khatib* / *Update Jadwal*) dan **Nama Pengurus**.

---

## 👥 Hak Akses Pengguna

| Peran | Akses |
| :--- | :--- |
| **Jamaah / Pengunjung** *(Tanpa Login)* | Mode **Read-Only** (melihat statistik, jadwal 2027, menyalin ringkasan jadwal, dan melihat riwayat). |
| **Pengurus DKM** *(Login + 4 Digit PIN)* | Akses penuh: mengedit/mengisi jadwal, menggunakan menu **Hubungi Khatib**, dan mencatat log undangan. |

**Daftar Pengurus Terdaftar:**
- **Andhika**
- **Wahyudi**
- **Fadli**
- **Majdi**

> Sesi login disimpan di `localStorage` perangkat masing-masing sehingga pengurus tidak perlu berulang kali memasukkan PIN, dan dapat mengganti akun atau keluar kapan saja.

---

## 📖 Panduan Penggunaan

### Untuk Pengurus DKM
1. Buka aplikasi melalui browser laptop atau HP.
2. Klik tombol **Masuk Pengurus** di pojok kanan atas, pilih nama Anda (**Andhika**, **Wahyudi**, **Fadli**, atau **Majdi**), lalu masukkan **4 digit PIN**.
3. **Mengisi atau memperbarui jadwal:**
   - Buka tab **Dashboard Utama**, cari tanggal yang ingin diisi, lalu klik **Edit / Isi Jadwal**.
   - Pilih nama khatib dari daftar (atau ketik manual), pilih *Pembaca Maklumat*, atur *Status* (`Belum Dihubungi` / `Terjadwal` / `Terkonfirmasi` / `Perlu Pengganti`), lalu klik **Simpan Perubahan**.
4. **Mengundang khatib untuk tanggal kosong:**
   - Buka tab **Hubungi Khatib**.
   - Pilih Ustadz pada **Langkah 1**, sesuaikan tanggal kosong yang ditawarkan pada **Langkah 2**, lalu klik **Kirim via WhatsApp** atau **Salin Draf Pesan** pada **Langkah 3**.
   - Aktivitas menghubungi Ustadz akan otomatis tercatat pada tab **Riwayat Log**.
5. Klik tombol **Refresh** kapan saja untuk menyinkronkan perubahan terbaru dari pengurus lain.

### Tips Pintasan di HP (Seperti Aplikasi)
- **Android (Chrome):** Buka link aplikasi → ketuk menu `⋮` → pilih **Tambahkan ke layar utama** (*Add to Home screen*).
- **iPhone (Safari):** Buka link aplikasi → ketuk ikon **Share** (`⬆️`) → pilih **Tambahkan ke Layar Utama** (*Add to Home Screen*).

---

## ⚙️ Informasi Teknis

- **Stack:** Single-file HTML5, Tailwind CSS (CDN), Vanilla JavaScript.
- **Backend:** Google Apps Script Web App (`GET` untuk mengambil `{ status, jadwal, logs, daftarKhatib }`, `POST` dengan `Content-Type: text/plain;charset=utf-8` untuk menyimpan perubahan jadwal dan log undangan).
- **Hosting:** Dapat dijalankan langsung secara lokal (`index.html`) atau di-host gratis melalui **GitHub Pages** / **Netlify**.
