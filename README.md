# FE — AI Innovator (Web Admin UMKM Sablon — Demo)

Frontend web admin untuk asisten pesanan WhatsApp UMKM sablon. Dibuat dengan **Next.js 16 (App Router, Cache Components) + Tailwind CSS v4** — dibagikan terpisah supaya tim backend bisa mencobanya sendiri.

> ⚠️ **Semua data di sini dummy/contoh** (nama toko, alamat, nomor telepon, pelanggan, pesanan) — belum terhubung ke backend apa pun.

## Cara menjalankan

Prasyarat: **Node.js 22+** & npm 10.

```bash
npm install
npm run dev
```

Buka **http://localhost:3000** → otomatis diarahkan ke `/admin` (Dashboard).

Untuk build produksi: `npm run build && npm start`.

> 📌 **Catatan**: repo ini sengaja tanpa `.gitignore`. Kalau kamu ingin meng-commit perubahan, buat dulu `.gitignore` berisi `node_modules/` dan `/.next/` agar folder tersebut tidak ikut ter-push.

## Halaman

| Rute | Isi |
|---|---|
| `/admin` | Dashboard — KPI + pesanan terbaru (angka diturunkan dari data pesanan) |
| `/admin/orderan` | Semua pesanan: tab filter status, titik "belum dibaca", ACC/REJECT, konfirmasi pembayaran, **nota & QRIS** |
| `/admin/produk` | Katalog produk + tambah/edit/hapus (termasuk upload gambar via file picker) |
| `/admin/pelanggan` | Daftar pelanggan (diturunkan dari pesanan) + detail riwayat yang bisa dibuka ke detail order |

## Hal yang perlu diketahui tim backend

- **Satu sumber data**: `lib/mock/data.ts` — `CUSTOMERS`, `DASHBOARD_KPI`, dan `RECENT_ORDERS` semuanya diturunkan dari `ORDERS`, mencerminkan agregasi yang nanti dilakukan backend.
- **Estimasi selesai (FR-07)**: dihitung di frontend saat ACC — lihat `lib/estimasi.ts`. Rumus = hari antrean pesanan aktif + Σ ceil(qty ÷ kapasitas harian) + buffer 1 hari, + peringatan bila melewati deadline (FR-07.2). Backend tinggal meniru logika yang sama.
- **Nota & QRIS**: digenerate client-side (`lib/nota.ts`, pdf-lib + qrcode) — saat backend siap, ganti ke `GET /api/orders/{order_no}/invoice` & `/qris`.
- **Aksi UI ↔ endpoint**: semua handler di halaman sudah diberi komentar yang menunjuk endpoint tujuan (mis. ACC → `PATCH /api/orders/{order_no}/status`, buka detail → `PATCH .../seen`, konfirmasi bayar → `PATCH .../payment`).
- **Belum ada lapisan API**: halaman masih membaca mock langsung; titik integrasi cukup diganti dari `lib/mock/data` ke fetch.

## Kontrak visual

Warna utama maroon `#800000`; font Anton (judul), Poppins (teks), monospace untuk nota/angka/order ID. Design token ada di `app/globals.css` (`@theme`).
