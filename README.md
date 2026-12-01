# Dokumentasi Evaluasi Tim Harga Se-Provinsi Babel

Halaman berisi link undangan, daftar hadir, materi, dan dokumen kegiatan lainnya. Datanya dibaca dari Google Spreadsheet, jadi cukup edit spreadsheet untuk menambah atau mengubah dokumen.

## 1. Siapkan spreadsheet

Buat Google Sheet dengan baris pertama persis seperti ini:

| Kategori | Judul | Link | Tanggal | Keterangan |
|---|---|---|---|---|
| Undangan | Surat undangan evaluasi | https://drive.google.com/... | 2026-11-10 | |
| Daftar Hadir | Daftar hadir hari 1 | https://forms.gle/... | 2026-11-12 | |
| Materi | Paparan harga kab/kota | https://drive.google.com/... | 2026-11-12 | |

- **Kategori**: bebas (Undangan, Daftar Hadir, Materi, Notulen, Foto, dst.). Tombol filter dibuat otomatis.
- **Link**: harus diawali `http://` atau `https://`.
- **Tanggal**: format `2026-11-12` (tahun-bulan-tanggal).
- Pastikan setiap file di Google Drive sudah dibagikan dengan akses "Siapa saja yang memiliki link".

## 2. Publikasikan spreadsheet sebagai CSV

1. Di Google Sheets: **File → Bagikan → Publikasikan ke web**.
2. Pilih sheet yang dipakai, ubah format menjadi **Nilai yang dipisahkan koma (.csv)**.
3. Klik **Publikasikan**, lalu salin link yang muncul.

## 3. Pasang link di halaman

Buka `index.html`, cari baris ini, lalu tempel link CSV di antara tanda kutip:

```js
const SHEET_CSV_URL = "";
```

## 4. Upload ke GitHub

1. Buat repository baru di github.com (contoh nama: `evaluasi-tim-harga-babel`), pilih **Public**.
2. Klik **Add file → Upload files**, unggah `index.html` dan `README.md`, lalu **Commit changes**.
3. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Halaman bisa dibuka di `https://USERNAME.github.io/evaluasi-tim-harga-babel/`.

## Catatan

- Repository publik dan spreadsheet yang dipublikasikan bisa dibaca siapa saja yang punya link. Jangan masukkan data pribadi atau dokumen internal yang tidak boleh terbuka.
- Perubahan di spreadsheet biasanya muncul di halaman dalam beberapa menit.
