# Membuat APK revaldostore lewat GitHub (tanpa Android Studio)

GitHub akan membuat APK di server mereka secara gratis. Anda hanya butuh browser dan akun GitHub.
Isi aplikasi (`www/index.html`) tidak diubah.

## Langkah
1. Buka https://github.com dan buat akun gratis (Sign up). Lewati jika sudah punya.
2. Klik tanda **+** di kanan atas, pilih **New repository**.
   - Repository name: `revaldostore-app`
   - Pilih **Public** (atau Private, keduanya bisa)
   - Klik **Create repository**
3. Di halaman repository baru, klik link **uploading an existing file**.
4. Ekstrak `revaldostore-github.zip`, buka foldernya, lalu pilih SEMUA isinya (folder `www`, folder `.github`, `package.json`, `package-lock.json`, `capacitor.config.json`, `.gitignore`) dan seret ke halaman GitHub. Tunggu semua file selesai diunggah, lalu klik **Commit changes**.
5. Periksa bahwa file `.github/workflows/build-apk.yml` ada di repository. Jika folder `.github` tidak ikut terunggah:
   - klik **Add file > Create new file**
   - pada kolom nama, ketik: `.github/workflows/build-apk.yml`
   - salin seluruh isi file `build-apk.yml` dari ZIP, tempel, lalu **Commit changes**
6. Buka tab **Actions**.
   - Jika muncul tombol untuk mengaktifkan workflow, klik **I understand my workflows, go ahead and enable them**.
   - Proses "Build APK" biasanya berjalan otomatis setelah commit. Jika belum, pilih **Build APK** di kiri, lalu **Run workflow**.
7. Tunggu sekitar 5 sampai 10 menit sampai muncul tanda centang hijau.
8. Klik proses yang berhasil itu, scroll ke bagian **Artifacts**, unduh **revaldostore-apk**. Ekstrak ZIP-nya untuk mendapat `app-debug.apk`.
9. Salin `app-debug.apk` ke HP Android, buka, izinkan pemasangan dari sumber tidak dikenal, lalu pasang.

## Jika gagal (tanda silang merah)
Klik prosesnya, klik langkah yang berwarna merah, salin pesan error-nya, dan kirim ke asisten untuk diperbaiki.

## Catatan
- Aplikasi butuh internet agar kode QR dan font tampil (sama seperti versi web).
- Artifact hasil build disimpan GitHub selama 90 hari. Unduh dan simpan APK-nya.
- Login admin demo: admin / admin123.
