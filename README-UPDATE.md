# Kupon Rewang VIP v2.1 — Ringkasan Update

File dalam paket ini:
- `index.html`: halaman tamu & landing page publik (khusus GitHub Pages, tanpa panel admin).
- `admin.html`: aplikasi admin lengkap (dipakai otomatis oleh GitHub Actions sebagai `www/index.html` APK).
- `og-kupon.jpg`: gambar preview tautan WhatsApp 1200x630 px (safe-zone tengah).
- `icon-512.png`: ikon persegi 1:1 untuk favicon, apple-touch-icon, dan launcher APK Android.
- `capacitor.config.json` & `package.json`: konfigurasi Capacitor v6 (`com.rewang.kupongosok`).
- `.gitignore`: mengabaikan `node_modules/`, `android/`, `www/`, dan `dist-apk/` agar repo tetap bersih.
- `.github/workflows/build-apk.yml`: workflow build APK otomatis dengan filter `paths:`, auto-icon + adaptive icon, `<queries>` WhatsApp Android 11+, auto-version, dan dukungan keystore tetap via GitHub Secrets.
- `config.example.json`: contoh struktur `config.json` publik (tanpa kontak teman).
