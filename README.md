# Kalender 2027 — Aplikasi APK Ramah Lansia & Versi Cetak 1 Lembar HVS

Kalender Nusantara lengkap (Desember 2026 – Januari 2028) yang dirancang khusus untuk **orang tua, nenek, dan kakek** agar mudah dilihat di HP Android (termasuk tanpa internet/offline), lengkap dengan penanggalan **Masehi**, **Jawa (Kurup Asapon)**, **Tionghoa / Imlek Astronomis**, dan **Tanggal Merah Resmi RI**.

## Fitur Utama UI Lansia (`www/index.html`)
- **1 Bulan Penuh per Layar & Kartu Detail Besar di Atas:** Begitu aplikasi dibuka, langsung terlihat jelas hari, weton lengkap, tanggal Jawa, wuku, tanggal Imlek, dan status apakah hari ini tanggal merah/cuti bersama.
- **Tulisan Besar + Pengatur Ukuran Huruf:** Pilihan **Sedang**, **Besar** *(bawaan)*, dan **Sangat Besar** dengan kontras tinggi di atas latar kertas hangat anti-silau.
- **Pasaran Jawa Tidak Disingkat:** Menampilkan langsung `Legi`, `Pahing`, `Pon`, `Wage`, `Kliwon` pada tiap tanggal.
- **Tombol Baca Suara (`🔊 Baca`):** Membacakan tanggal terpilih, hitungan Jawa, China, dan status hari libur dalam Bahasa Indonesia dengan tempo tenang.
- **Navigasi Mudah:** Tombol besar `◀ Lalu`, `Depan ▶`, `Ke Hari Ini`, `Semua Tanggal Merah`, pilih bulan cepat 1 ketukan, serta mendukung geser layar kiri/kanan.
- **100% Offline:** Seluruh data dan tampilan berjalan lokal di dalam APK tanpa perlu koneksi internet.

## Cara Mendapatkan File `.apk`
Proyek ini sudah dibungkus dengan **Capacitor Android** (`android/`) dan **GitHub Actions** (`.github/workflows/build-apk.yml`):

1. **Otomatis lewat GitHub Actions (Tanpa install Android Studio di laptop):**
   - Push repositori ini ke GitHub (`main` / `master`).
   - Buka tab **Actions** di GitHub → pilih workflow **Build APK Kalender 2027** → unduh artifact **`Kalender-2027-Nenek-Kakek-APK`**.
   - Ekstrak file `.zip` tersebut untuk mendapatkan `Kalender-2027-Nenek-Kakek.apk`, kirim ke HP Nenek/Kakek (misalnya via WhatsApp/kabel), lalu tap untuk pasang.
2. **Build Lokal (jika sudah memasang JDK 21 & Android SDK):**
   ```bash
   npm install
   npx cap sync android
   cd android
   ./gradlew assembleDebug
   ```
   Hasil APK akan berada di `android/app/build/outputs/apk/debug/app-debug.apk`.

## Versi Cetak 1 Lembar HVS
- [`www/cetak-hvs.html`](www/cetak-hvs.html) — Versi broadsheet 12 bulan dalam 1 lembar HVS (A4 & F4).
- [`kalender-2027-hvs-a4.pdf`](kalender-2027-hvs-a4.pdf) — PDF siap cetak A4 Potret (`210 × 297 mm`).
- [`kalender-2027-hvs-f4.pdf`](kalender-2027-hvs-f4.pdf) — PDF siap cetak F4/Folio Potret (`215 × 330 mm`).

## Referensi Data
- **SKB 3 Menteri RI Tahun 2027** (No. 1205/2026, No. 3/2026, No. 2/2026): **18 Hari Libur Nasional** dan **8 Hari Cuti Bersama** (termasuk 2 kali Isra Mikraj pada 5 Jan & 26 Des 2027). Penetapan 1 Ramadan, Idulfitri, dan Iduladha tetap merujuk Sidang Isbat Kemenag RI.
- **Kalender Jawa (Kurup Asapon):** Tahun **1960 Be** hingga 5 Juni 2027 dan **1961 Wawu** mulai **1 Sura 1961** (Minggu Wage, 6 Juni 2027).
- **Kalender China / Imlek (CST UTC+8):** Tahun Baru Imlek 2578 Kongzili (Shio Kambing Api 丁未) pada **Sabtu, 6 Februari 2027**.
