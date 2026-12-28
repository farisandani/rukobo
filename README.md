# Stok & Kas Rumah Kopi Bogor (versi Vercel)

Tampilan aplikasi di-hosting di Vercel. Data tetap tersimpan di Google Spreadsheet
melalui Google Apps Script (Code.gs).

## Isi folder
- `index.html`: tampilan aplikasi (sama dengan versi Apps Script)
- `config.js`: berisi URL Web App Apps Script (berakhiran `/exec`)
- `manifest.webmanifest`, `sw.js`, `icons/`: agar bisa dipasang di layar utama HP
- `vercel.json`: pengaturan Vercel

## Ikon
Semua ikon dibuat dari logo resmi Rumah Kopi Bogor: `favicon.ico`, `icons/favicon.svg`,
dan `icons/logo-*.png` untuk layar utama HP.

## Setelah mengubah Code.gs
Selalu perbarui deploy Apps Script: Deploy > Manage deployments > Edit >
Version: New version > Deploy. URL `/exec` tetap sama, jadi `config.js` tidak perlu diubah.

## Status pengguna
Diatur owner di menu Pengaturan > Pengguna.
- **Owner**: semua fitur.
- **Pegawai**: absensi miliknya sendiri saja.
