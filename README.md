# Alodia Digital Promo Scraper

CLI dan module ESM untuk mengambil tautan promo dari halaman [Alodia Digital Promo](https://alodiadigital.com/promo/). Output hanya berupa URL halaman promo; scraper tidak mengunduh atau mengembalikan gambar.

## Syarat

- Node.js 18 atau lebih baru.
- Tidak ada dependensi npm.
- Koneksi internet ke Alodia Digital.

## CLI

Ambil seluruh tautan promo aktif dan arsip yang tersedia pada halaman daftar:

```bash
node alodia.js
```

Output default adalah JSON array:

```json
[
  "https://alodiadigital.com/promo/nataru-2026"
]
```

Tampilkan satu URL per baris:

```bash
node alodia.js --text
```

URL halaman daftar dapat ditentukan secara eksplisit:

```bash
node alodia.js --url 'https://alodiadigital.com/promo/'
```

Lihat bantuan:

```bash
node alodia.js --help
```

## Module ESM

```js
import { scrapeAlodiaPromos } from './alodia.js';

const links = await scrapeAlodiaPromos();
console.log(links); // string[] berisi URL promo saja
```

Gunakan URL daftar secara eksplisit jika diperlukan:

```js
const links = await scrapeAlodiaPromos('https://alodiadigital.com/promo/');
```

Fungsi parser HTML juga diekspor untuk memproses dokumen yang sudah dimiliki:

```js
import { extractPromoLinks } from './alodia.js';

const links = extractPromoLinks(html);
```

## Cara kerja

- Membaca HTML halaman `/promo/` dengan `fetch` bawaan Node.js.
- Membatasi ekstraksi pada artikel berkelas `promo-card` di dalam `<main>`.
- Menerima tautan detail berpola `/promo/<slug>` pada host Alodia Digital.
- Menormalkan URL ke HTTPS dan `alodiadigital.com`, menghapus query/hash, serta menghilangkan duplikat.
- Tidak mengambil gambar, ikon, stylesheet, JavaScript, atau halaman detail promo.
- Membatasi respons HTML hingga 5 MiB dan waktu permintaan hingga 15 detik.

Struktur HTML situs dapat berubah. Jika daftar promo kosong atau terjadi HTTP 403/429, hentikan sementara dan periksa halaman melalui browser. Scraper tidak mencoba melewati pembatasan akses. Gunakan sesuai ketentuan dan izin situs.

## Cek sintaks

```bash
node --check alodia.js
```

## Lisensi

MIT. Proyek ini independen dan tidak berafiliasi dengan Alodia Digital.
