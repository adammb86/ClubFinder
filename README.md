# ClubFinder

Aplikasi web untuk mencari klub sepak bola, dibuat dengan JavaScript, Web Components, dan Webpack.

## Yang bisa dicoba

Ketik nama klub, misalnya `Arsenal`, lalu tekan **Search**. Hasilnya menampilkan gambar dan keterangan klub. Datanya berisi tujuh klub Inggris dan tersimpan di dalam kode.

## Cara tercepat

Hasil build sudah tersedia di repo ini. Unduh reponya, lalu buka `dist/index.html` di browser. Koneksi internet diperlukan untuk memuat gambar klub.

## Menjalankan dari kode sumber

Kebutuhan: Node.js 16 atau yang lebih lama. Webpack versi proyek ini gagal di Node.js 17 ke atas.

```bash
git clone https://github.com/adammb86/ClubFinder.git
cd ClubFinder
npm install
npm run start-dev
```

Buka alamat yang muncul di terminal, biasanya `http://localhost:8080`. Untuk membuat ulang folder `dist`, jalankan `npm run build`.

## Isi proyek

- `src/app.js`: titik awal aplikasi
- `src/script/component/`: Web Components untuk judul, kolom pencarian, daftar, dan kartu klub
- `src/script/data/`: data klub dan fungsi pencarian
- `src/script/view/main.js`: menghubungkan pencarian dengan tampilan
- `webpack.*.js`: pengaturan build untuk pengembangan dan produksi

## Sumber

Gambar klub dimuat dari [TheSportsDB](https://www.thesportsdb.com/).
