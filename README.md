# AfStudio Shopee (PWA Siap Instal di HP)

Paket ini berisi seluruh file yang dibutuhkan agar **AfStudio Shopee** bisa di-hosting gratis di **GitHub Pages** dan **diinstal langsung ke layar utama HP Android/iPhone** sebagai aplikasi (PWA).

## Isi Paket
- `index.html` — Aplikasi utama AfStudio Shopee (foto produk -> video promosi 9:16).
- `manifest.json` — Konfigurasi PWA (nama aplikasi, tema warna, mode layar penuh).
- `sw.js` — Service Worker agar muncul tombol **Instal Aplikasi** di Chrome Android.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi di layar utama HP.

## Cara Upload ke GitHub Pages (3 Menit)
1. Ekstrak file ZIP ini.
2. Buat repository baru (Public) di GitHub, misalnya `afstudio-shopee`.
3. Klik **Add file -> Upload files**, lalu unggah kelima file (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) dan klik **Commit changes**.
4. Buka **Settings -> Pages**, pilih Branch `main` folder `/ (root)`, lalu klik **Save**.
5. Buka link `https://<username>.github.io/afstudio-shopee/` di Chrome HP, lalu ketuk tombol **Instal di HP** di pojok kanan atas!
