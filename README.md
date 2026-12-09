# User Guidance Generator (PWA)

Aplikasi web untuk membuat dokumen User Guidance / Juklak.

## Cara pakai (browser)

1. Buka folder ini lewat web server lokal (PWA **wajib** HTTPS atau `localhost`).
2. Contoh cepat:

```bash
# Python
python3 -m http.server 8080

# atau Node
npx serve .
```

3. Buka `http://localhost:8080` di Chrome / Edge.
4. Klik tombol **Install app** di toolbar, atau menu browser → **Install app**.

Setelah terpasang, aplikasi muncul seperti program desktop dan bisa dibuka offline (halaman utama + asset yang sudah di-cache).

## Isi paket

| File | Keterangan |
|------|------------|
| `index.html` | Aplikasi utama |
| `manifest.webmanifest` | Konfigurasi PWA |
| `sw.js` | Service worker (cache offline) |
| `icon-192.png` / `icon-512.png` | Ikon install |
| `apple-touch-icon.png` | Ikon iOS / Safari |
| `cover-astra.png` | Cover default dokumen |
| `vendor/docx.iife.js` | Library export Word |

## Catatan

- Install PWA hanya muncul di browser yang mendukung (Chrome, Edge, dll.) dan saat situs dilayani dari `localhost` atau HTTPS.
- Data proyek disimpan di browser (IndexedDB / localStorage) pada perangkat itu sendiri.
