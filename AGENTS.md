# AGENTS.md

Aplikasi Web Telegram satu file ("Inventaris Kendaraan Roda 2") untuk pendataan aset kendaraan roda dua. Seluruh kode ada di `index.html` (HTML, CSS, dan JS vanilla inline). Tidak ada proses build, package manager, daftar dependensi, maupun test suite — backend-nya adalah Google Apps Script eksternal yang tidak disimpan di repo ini.

## Deploy / verifikasi
- Situs statis GitHub Pages dengan domain kustom `kdo.kanto.my.id`; `CNAME` wajib ada untuk domain tersebut — jangan dihapus atau diubah.
- Edit `index.html` langsung, commit, lalu buka di browser atau Telegram Web App untuk menguji. Tidak ada perintah lint/typecheck/test.
- URL Google Apps Script live tertanam di `SCRIPT_URL`; pengujian simpan akan menulis ke spreadsheet asli. Hindari mengirim payload uji coba kecuali memang disengaja.

## Kontrak backend (Google Apps Script)
- `GET SCRIPT_URL` mengembalikan `{ status: 'ok', lookups: { r2, asetr2, outlet, parameter }, data }`; item `lookups.asetr2` berbentuk `{ no_aset, outlet, area, "nama aset" }` (dari sheet `asetr2`), item `lookups.outlet` berbentuk `{ area, outlet }`.
- Simpan data adalah `POST SCRIPT_URL` dengan body string JSON dan header `Content-Type: text/plain;charset=utf-8`. Ini request sederhana yang menghindari preflight CORS — pertahankan `text/plain`; jika diganti ke `application/json`, CORS Apps Script akan rusak.
- Simpan dianggap berhasil jika `status` yang dikembalikan `saved`, `ok`, atau `success`; pesan sukses membaca nomor urut dari `no ?? row ?? id`. Kegagalan memakai `message` bila ada.
- Key payload (snake_case): `area, outlet, no_aset, no_pol, merk_tipe, tahun, no_rangka, no_mesin, lokasi_aktual, pic_user, jab_user, status_kepemilikan, status_penggunaan, kondisi_fisik, frekuensi_utilisasi, status_stnk, tgl_jt_pajak, status_bpkb, kesesuaian_data_fisik`.
- Key `lookups.parameter` dicocokkan tanpa membedakan huruf besar/kecil dan tanda baca melalui `getParamListByAliases` (mis. `kesesuaian data-fisik`, `cub`/`sport`/`trail`, `kolom l/m/n`). Jaga agar alias ini tetap kompatibel dengan header parameter di spreadsheet.

## Konvensi frontend
- Semua label UI, validasi, status, dan pesan error berbahasa Indonesia; pertahankan bahasa Indonesia untuk teks baru.
- Normalizer bersama harus konsisten antara simpan, cek duplikat, dan lookup: `no_pol` melalui `formatNoPol` (huruf besar, pola validasi `^[A-Z]{1,2}-\d{1,4}-[A-Z]{1,3}$`); `no_mesin` dan `no_rangka` dijadikan huruf besar lewat `normalizeText`; `no_aset` menerima 15 digit (otomatis diberi awalan `ASSET`) atau 20 karakter penuh, dengan pola validasi `^ASSET\d{15}$`.
- Submit menolak duplikat (`no_pol`, `no_mesin`, atau `no_rangka` yang sudah ada di `savedRecords` setelah dinormalisasi) dan menampilkan outlet/area pemilik data tersebut.
- Saat mengetik `no_pol`, `merk_tipe`, `tahun`, `no_rangka`, dan `no_mesin` terisi otomatis dari `lookups.r2`; jika `no_pol` tidak ditemukan di lookup, keempat field tersebut dikosongkan. Pemilihan `area` mengalirkan pilihan `outlet` dan datalist `lokasi_aktual`. Saran autocomplete `no_aset` berasal dari `lookups.asetr2` yang difilter persis berdasarkan `outlet` terpilih dan tidak ditampilkan sebelum outlet dipilih.
- `renderRekapSummary` mengagregasi `savedRecords` per area, jenis motor hasil klasifikasi `merk_tipe` via `lookups.parameter` (`Cub`/`Sport`/`Trail`, plus `Lainnya` hanya jika ada), dan `status_penggunaan`; kolom status yang totalnya nol disembunyikan.
- SDK Telegram WebApp dimuat dari telegram.org tetapi opsional: semua pemanggilan memakai optional chaining (`tg?.showAlert`, dll.), sehingga halaman harus tetap berfungsi sebagai web biasa. Warna tema memakai variabel CSS `--tg-theme-*` dengan fallback terang.
- Setelah simpan berhasil, form di-reset dan `loadInitialData()` mengambil ulang lookup serta data dari spreadsheet.
