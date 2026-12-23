# ESDM Tennis Club - Buku Kas (GitHub Pages + Firebase)

Anggota membuka tanpa login. Hanya bendahara yang bisa mengubah data.

## A. Firebase (database)
1. Buka https://console.firebase.google.com, masuk dengan akun Google, **Add project** (mis. `esdm-tennis`). Analytics boleh dimatikan.
2. Menu **Firestore Database** > **Create database** > lokasi `asia-southeast2` (Jakarta) > **Production mode**.
3. Tab **Rules**: hapus isinya, tempel isi `firestore.rules`, ganti `bendahara@contoh.com` dengan email bendahara (huruf kecil), lalu **Publish**.
4. Menu **Authentication** > **Get started** > **Sign-in method** > aktifkan **Email/Password**.
5. Tab **Users** > **Add user**: email bendahara yang sama, dengan password yang kuat. Inilah password admin.
6. **Authentication > Settings > User actions**: matikan **Enable create (sign-up)**.
7. **Project settings** (ikon roda gigi) > **Your apps** > ikon Web `</>` > daftarkan aplikasi. Salin `apiKey`, `authDomain`, `projectId`, `appId`.

## B. Isi konfigurasi
Buka `firebase-config.js` dengan Notepad. Tempel keempat nilai tadi dan ganti `ADMIN_EMAIL` dengan email bendahara. Simpan.
`apiKey` memang boleh terlihat publik; yang melindungi data adalah Rules. Jangan pernah menulis password di file.

## C. GitHub (hosting)
1. Buat akun di https://github.com, lalu **New repository** bernama `kas-tenis`, pilih **Public**.
2. **Add file > Upload files**: unggah `index.html`, `firebase-config.js`, `mural.jpg`, `riau.png`, `data-awal.json`, `README.md`. Lalu **Commit changes**.
3. **Settings > Pages** > Source: **Deploy from a branch** > `main` / `(root)` > **Save**.
4. Tunggu beberapa menit. Alamat aplikasi: `https://NAMAPENGGUNA.github.io/kas-tenis/`. Inilah link yang dibagikan.

## D. Pertama kali dipakai
1. Buka alamat tersebut, tekan ikon orang, masukkan password admin.
2. Tekan **Impor data awal** (sekali saja).
3. Setelah data masuk, hapus `data-awal.json` dari repository.

## Perlu diketahui
- Repository dan halaman bersifat publik: siapa pun yang punya link bisa melihat nama anggota, tagihan, dan nomor rekening.
- Paket gratis Firebase (Spark) punya kuota harian; pantau di menu Usage.
- Data di versi ini terpisah dari versi claude.ai. Pakai salah satu saja supaya catatan tidak berbeda.

## Jika bermasalah
- Data tidak muncul: cek `firebase-config.js` dan pastikan Rules sudah di-Publish.
- "Gagal menyimpan": email di Rules, di `ADMIN_EMAIL`, dan di Users harus sama persis.
- Halaman 404: tunggu beberapa menit; nama file harus `index.html`.
