# Stok & Kas Rumah Kopi Bogor (versi Vercel)

Tampilan aplikasi di-hosting di Vercel. Data tetap tersimpan di Google Spreadsheet
melalui Google Apps Script (Code.gs).

## Isi folder
- `index.html`: tampilan aplikasi (sama dengan versi Apps Script)
- `config.js`: berisi URL Web App Apps Script (berakhiran `/exec`)
- `manifest.webmanifest`, `sw.js`, `icons/`: agar bisa dipasang di layar utama HP
- `lib/xlsx.js`: pembaca file Excel untuk Impor dari POST. (SheetJS 0.20.3, lisensi Apache 2.0)
- `vercel.json`: pengaturan Vercel

## Mengganti ikon dengan logo sendiri
Ganti file di folder `icons/` dengan logo Anda (format PNG, persegi, ukuran sama persis):
`icon-192.png` (192×192), `icon-512.png` (512×512), `apple-touch-icon.png` (180×180),
`favicon.png` (64×64). Nama toko di `manifest.webmanifest` juga bisa diubah.

## Setelah mengubah Code.gs
Selalu perbarui deploy Apps Script: Deploy > Manage deployments > Edit >
Version: New version > Deploy. URL `/exec` tetap sama, jadi `config.js` tidak perlu diubah.

## Status pengguna
Diatur owner di menu Pengaturan > Pengguna.
- **Owner**: semua fitur.
- **Pegawai**: absensi miliknya sendiri saja.
