# Panduan instalasi GitHub Pages + Apps Script Bridge

## A. Backend Apps Script
1. Buka proyek Apps Script yang saat ini digunakan aplikasi.
2. Backup proyek terlebih dahulu.
3. Tambahkan file HTML baru bernama `Bridge` dan salin isi `apps-script/Bridge.html`.
4. Pada `Code.gs`, ganti hanya fungsi `doGet()` menggunakan isi `apps-script/doGet-update.txt`. Jangan mengubah fungsi login, laporan, edit/hapus, atau fungsi lainnya.
5. Buka Project Settings > Script Properties, tambahkan:
   - Property: `GITHUB_PAGES_ORIGIN`
   - Value: `https://sinterkaka.github.io`
6. Deploy > Manage deployments > Edit > New version > Deploy.
7. Salin URL Web App berakhiran `/exec`.

## B. Frontend GitHub
1. Buka `index.html`.
2. Cari `PASTE_APPS_SCRIPT_WEB_APP_URL_HERE`.
3. Ganti dengan URL Web App `/exec` hasil deployment. URL ini bukan password, tetapi jangan menaruh API secret di frontend.
4. Simpan.
5. Unggah isi folder ini ke repository `sinterkaka/kehadiran-guru-smpn2-poncol` pada branch `main`.

## C. Aktifkan GitHub Pages
1. Repository > Settings > Pages.
2. Build and deployment: Deploy from a branch.
3. Branch: `main`; folder: `/(root)`.
4. Save.
5. Tunggu proses publikasi, lalu buka `https://sinterkaka.github.io/kehadiran-guru-smpn2-poncol/`.

## D. Pengujian wajib
- Buka halaman GitHub Pages dan pastikan tidak muncul `google is not defined`.
- Uji login akun Admin dan Guru Piket.
- Uji baca ringkasan dan laporan.
- Uji input satu data percobaan, edit, hapus, dan cetak.
- Periksa spreadsheet bahwa perubahan masuk ke sheet yang benar.
- Setelah pengujian, hapus data percobaan.

## E. Batasan keamanan
Repository ini Public. Karena itu jangan masukkan `Code.gs` lengkap, Spreadsheet ID jika tidak diperlukan, data pribadi, password, PasswordSalt, PasswordHash, token sesi, atau secret apa pun. Spreadsheet harus tetap dibatasi melalui izin Google. Backend tetap melakukan pemeriksaan peran dan token pada setiap operasi.
