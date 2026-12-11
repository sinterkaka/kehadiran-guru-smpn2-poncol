# Kehadiran Guru SMP Negeri 2 Poncol

Frontend publik untuk GitHub Pages. Backend dan database tetap berada di Google Apps Script dan Google Spreadsheet.

## Isi paket
- `index.html`: halaman aplikasi dengan komunikasi postMessage ke iframe bridge Apps Script.
- `apps-script/Bridge.html`: file HTML baru yang harus ditambahkan ke proyek Apps Script.
- `apps-script/doGet-update.txt`: penggantian fungsi `doGet()`.
- `docs/`: panduan pemasangan dan keamanan.

## Penting
Jangan unggah `Code.gs` lengkap ke repository Public karena di dalamnya terdapat identitas Spreadsheet. Jangan unggah data guru, password, hash password, token, atau isi spreadsheet.

Sebelum GitHub Pages dapat digunakan, backend Apps Script perlu diperbarui dengan Bridge.html dan doGet baru, lalu URL deployment `/exec` dimasukkan ke `GAS_BRIDGE_URL` di `index.html`.
