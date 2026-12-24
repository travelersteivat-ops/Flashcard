# Panduan Pasang Sinkron HanziCraft (Android + GitHub Pages + Firebase)

Repositori target: `travelersteivat-ops/Trv`  
URL live: `https://travelersteivat-ops.github.io/Trv/`  
Proyek Firebase: `HanziFlashcard` (`hanziflashcard-6c3a3`)

## 1. Upload file ke GitHub (`travelersteivat-ops/Trv`)
Upload semua file berikut ke folder utama (root) repositori:
- `firebase-sync.js`
- `sw.js`
- `manifest.json`
- `icon-192.png`
- `icon-512.png`
- `icon-maskable-192.png`
- `icon-maskable-512.png`
- `index.html` (file v14.12.01.F Anda setelah diberi 2 potongan di `POTONGAN-INDEX-HTML.txt`)

## 2. Setting Firebase Console (`hanziflashcard-6c3a3`)
1. **Authentication > Sign-in method**: aktifkan **Email/Password**.
2. **Authentication > Settings > Authorized domains**: pastikan `travelersteivat-ops.github.io` ada di daftar.
3. **Firestore Database > Rules**: tempel isi file `firestore.rules`, lalu tekan **Publish**.
4. **App Check**: jangan set Firestore ke **Enforced** sebelum reCAPTCHA dikonfigurasi (kalau di-enforce tanpa token provider, HP & tablet akan otomatis ditolak membaca/menulis data!).
5. **Project settings > General > Your apps (Web)**: salin seluruh blok `const firebaseConfig = { ... };`.

## 3. Cara Pakai di Tablet (Sumber Data) & HP (POCO F7)
1. Buka `https://travelersteivat-ops.github.io/Trv/` di **tablet** (jika pernah install PWA lama, hapus cache browser / buka ulang agar `sw.js` v2 aktif).
2. Ketuk ikon **Awan (Sync)** di pojok kanan atas header (atau buka **Data > Sinkron Lintas Perangkat**).
3. Tempel seluruh `const firebaseConfig = { ... };` di kotak **Konfigurasi Firebase**, lalu tekan **Simpan Config & Hubungkan**.
4. **Daftar / Masuk** menggunakan Email & kata sandi.
5. Di **tablet** (perangkat yang sudah punya kosakata lengkap), tekan **Push Semua (20 Bucket)**.
6. Di **HP (POCO F7)**, tempel `firebaseConfig` yang sama, **Masuk dengan Email & sandi yang sama**, lalu tekan **Pull & Gabung** (setelah itu sinkron berjalan otomatis real-time + otomatis cek ulang saat kembali membuka app!).

## 4. Opsi Sinkron Google Drive
Di jendela ikon **Awan > tab Google Drive**:
- **Mode Cepat (Tanpa Setup)**: klik **Unduh JSON ke Drive** / **Impor & Gabung JSON** — di Android langsung terbuka picker Google Drive tanpa perlu Google Cloud Console.
- **Mode API Langsung (Opsional)**: masukkan **Google OAuth Web Client ID** (Authorized JS Origin: `https://travelersteivat-ops.github.io`, scope `drive.file`) untuk simpan/gabung otomatis ke file `hanzicraft-sync.json`.

## 5. Cek Cepat Kalau Tablet -> HP Masih Belum Muncul
Tekan tombol **Diagnostik** di dalam jendela Sync:
- **UID berbeda?** Pastikan kedua perangkat login memakai email yang persis sama.
- **`permission-denied`?** Pastikan `firestore.rules` sudah di-Publish.
- **App Check?** Pastikan status Enforcement Firestore belum aktif.
- **Data tidak langsung tampil di layar?** Pastikan toggle **Auto-Muat Ulang** aktif atau tekan tombol **Muat Ulang** pada banner biru yang muncul setelah Pull selesai.
