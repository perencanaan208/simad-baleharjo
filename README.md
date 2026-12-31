# SIMAD Baleharjo — aplikasi penuh di Vercel

Aplikasi sekarang berjalan langsung di Vercel (bukan iframe). Google Apps Script hanya menjadi
**API penyimpan data** ke Google Spreadsheet dan Google Drive yang sudah ada (data tidak berpindah).

## Isi folder
| Berkas | Fungsi |
|---|---|
| `index.html` | Aplikasi lengkap (halaman login + semua menu) |
| `config.js` | Tempat menaruh alamat API (Web App Apps Script) |
| `vercel.json` | Pengaturan header dan cache Vercel |
| `manifest.webmanifest`, `icon-*.png` | Agar bisa dipasang sebagai aplikasi (Install) |

## Langkah 1 — Perbarui Apps Script
1. Buka proyek Apps Script lama, ganti seluruh isi **Code.gs** dengan `Code.gs` dari paket ini.
2. Buka **Project Settings → Script properties → Add script property**:
   - Nama: `SIMAD_PASSWORD`  Nilai: password pilihan Anda (disarankan 10 karakter atau lebih).
3. **Deploy → Manage deployments → ikon pensil → Version: New version → Deploy**
   - Execute as: **Me**
   - Who has access: **Anyone** (bukan "Anyone with Google account")
   - Alamat `/exec` tetap sama dengan yang lama. Salin alamat itu.
4. Jika Google meminta otorisasi ulang, setujui (akses Spreadsheet dan Drive).

## Langkah 2 — Pasang di Vercel
1. Buka `config.js`, ganti `GANTI_DENGAN_ALAMAT_WEB_APP_ANDA` dengan alamat `/exec` dari langkah 1.
2. Deploy folder ini ke project Vercel `simad-baleharjo` (ganti isi project pembungkus iframe yang lama):
   unggah lewat Git atau `vercel --prod` dari dalam folder ini. Tidak perlu build.
3. Buka `https://simad-baleharjo.vercel.app`, masuk memakai password tadi.

## Catatan penting
- **Login:** sesi berlaku 30 hari per perangkat. Mengganti `SIMAD_PASSWORD` otomatis mengeluarkan semua perangkat.
  Tombol **⎋ Keluar** ada di kanan atas. Setelah 10 kali salah password, login dikunci sekitar 10 menit.
- **Alamat Apps Script tidak lagi menampilkan aplikasi.** Membukanya langsung hanya menampilkan status API.
  Untuk kembali ke cara lama sementara, tambahkan Script property `SIMAD_LEGACY` = `1` (dan pastikan berkas HTML lama masih ada).
- **Data aman:** Spreadsheet, folder Drive arsip PDF dan foto tetap yang lama.
- **Pembaruan aplikasi berikutnya:** cukup ganti `index.html` lalu deploy ulang di Vercel (tanpa menyentuh Apps Script),
  kecuali ada perubahan pada `Code.gs`.
- **Offline/lambat:** data terakhir ditampilkan dari cache perangkat lalu diperbarui dari server; cache dihapus saat Keluar.
