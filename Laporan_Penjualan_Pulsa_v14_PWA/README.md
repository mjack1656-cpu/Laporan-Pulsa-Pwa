# Laporan Penjualan Pulsa & Layanan Keuangan (PWA Siap PWABuilder)

Isi paket ZIP:
- `index.html` — Aplikasi web utama (sudah terhubung ke `manifest.json` & Service Worker).
- `manifest.json` — Konfigurasi PWA (nama, tema warna, mode layar penuh, ikon).
- `sw.js` — Service Worker untuk dukungan offline.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi Android.

## Langkah Membuat APK lewat PWABuilder
1. Ekstrak seluruh isi file `.zip` ini ke satu folder.
2. Unggah folder tersebut ke hosting gratis ber-HTTPS, misalnya:
   - **Netlify Drop:** buka https://app.netlify.com/drop lalu seret folder hasil ekstrak ke sana. Salin tautan HTTPS yang muncul (misal `https://nama-aplikasi.netlify.app`).
   - Atau **GitHub Pages:** buat repositori baru, unggah semua file di atas, aktifkan **Settings → Pages → Branch: main**.
3. Buka **https://www.pwabuilder.com/**.
4. Tempel tautan HTTPS dari Netlify/GitHub Pages tadi, lalu klik **Start**.
5. Setelah skor PWA terbaca, klik **Package for Stores** → pilih **Android** → **Generate Package**.
6. Unduh hasil `.zip`, ekstrak, lalu install file `.apk` di HP Android Anda.
