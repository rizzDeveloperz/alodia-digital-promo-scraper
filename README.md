# Alodia Digital Promo Scraper

CLI dan module ESM untuk mengambil detail promo dari [Alodia Digital Promo](https://alodiadigital.com/promo/). Setiap hasil memuat URL produk, periode, kode kupon, deskripsi, serta tombol/link klaim atau beli. Scraper tidak mengunduh atau mengembalikan gambar.

## Syarat

- Node.js 18 atau lebih baru.
- Tidak ada dependensi npm.
- Koneksi internet ke Alodia Digital.

## CLI

```bash
node alodia.js
```

Output default adalah JSON array. Contoh bentuk hasil:

```json
[
  {
    "url": "https://alodiadigital.com/promo/nataru-2026",
    "judul": "Promo Nataru 2026 — Year End Sale",
    "periode": "25–31 Des 2026",
    "kodeKupon": ["WEBHOST40", "BOTHOST30"],
    "deskripsi": "Rayakan Natal dan Tahun Baru bersama Alodia Digital...",
    "tombol": {
      "teks": "Klaim Promo di Portal",
      "link": "https://portal.alodiadigital.com/"
    }
  }
]
```

Tampilkan format teks yang mudah dibaca:

```bash
node alodia.js --text
```

Gunakan URL daftar secara eksplisit atau lihat bantuan:

```bash
node alodia.js --url 'https://alodiadigital.com/promo/'
node alodia.js --help
```

## Module ESM

```js
import { scrapeAlodiaPromos } from './alodia.js';

const promos = await scrapeAlodiaPromos();
console.log(promos);
```

Setiap objek memiliki field berikut:

- `url`: URL canonical halaman promo/produk.
- `judul`: nama promo.
- `periode`: periode promo yang ditampilkan situs.
- `kodeKupon`: array seluruh kode kupon yang tersedia; satu promo dapat memiliki banyak kode untuk layanan/ekstensi berbeda.
- `deskripsi`: ringkasan resmi dari metadata atau konten detail, dibatasi hingga sekitar 500 karakter.
- `tombol`: objek `{ teks, link }` untuk tombol klaim/beli, atau `null` jika promo telah berakhir/tombol tidak tersedia. Scraper tidak mengarang link klaim untuk arsip.

Parser HTML juga diekspor:

```js
import { extractPromoCards, extractPromoDetails, extractPromoLinks } from './alodia.js';

const cards = extractPromoCards(listingHtml);
const detail = extractPromoDetails(detailHtml, cards[0]);
const links = extractPromoLinks(listingHtml); // helper kompatibilitas: URL saja
```

## Cara kerja

- Membaca artikel `promo-card` aktif dan arsip di dalam `<main>` pada halaman daftar.
- Membaca halaman detail setiap promo secara **berurutan dengan jeda 250 ms** untuk memperoleh kode kupon dan tombol klaim.
- Menormalkan URL, menghapus query/hash pada URL promo, serta menghilangkan duplikat.
- Tidak mengambil gambar, ikon, stylesheet, JavaScript, atau aset lainnya.
- Membatasi setiap respons HTML hingga 5 MiB dan waktu permintaan hingga 15 detik.

Struktur HTML situs dapat berubah. Scraper memvalidasi URL, field wajib, kupon, tombol, host redirect, content-type, encoding UTF-8, timeout 15 detik, dan ukuran respons maksimal 5 MiB. Jika data wajib tidak lengkap atau struktur berubah, proses berhenti dengan error yang menyebut promo terkait—tidak mengembalikan output yang tidak lengkap. Daftar tanpa kartu promo yang dapat dibaca juga ditolak agar kegagalan parser tidak dianggap sebagai hasil kosong yang sukses.

Jika terjadi HTTP 403/429 atau gangguan jaringan, hentikan sementara dan periksa halaman melalui browser. Scraper tidak mencoba melewati pembatasan akses. Gunakan sesuai ketentuan dan izin situs.

## Cek sintaks

```bash
node --check alodia.js
```

## Lisensi

MIT. Proyek ini independen dan tidak berafiliasi dengan Alodia Digital.
