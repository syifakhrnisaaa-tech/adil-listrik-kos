# Adil Listrik Kos

**Dibuat oleh:** [isi nama dan NIM] · Tugas IPPL Semester 5

Aplikasi web PHP untuk membagi tagihan listrik kos **secara adil** berdasarkan alat listrik yang dipakai tiap kamar.
Fitur utama bisa langsung dicoba **tanpa login** — halaman sudah terisi data contoh.

![Tampilan desktop](docs/bukti-desktop.png)

## Masalah yang diselesaikan

**Siapa yang mengalami:** saya sendiri dan teman-teman saya sebagai penghuni kos. Di tempat kami, listrik dipakai bersama lewat satu meteran dan tagihannya dibagi rata.

**Masalahnya:** pembagian rata terasa tidak adil karena pemakaian listrik tiap kamar tidak sama. Penghuni yang memakai lebih sedikit tetap membayar sebesar penghuni yang memakai lebih banyak.

**Yang ingin dilakukan dengan lebih mudah:** menentukan jumlah yang harus dibayar tiap kamar berdasarkan alat listrik yang benar-benar dipakai, dengan cara yang bisa dijelaskan dan diterima semua penghuni, lalu membagikan hasilnya ke penghuni lain.

## Fitur utama

**Kalkulator pembagian tagihan listrik per kamar.**

1. Isi total tagihan bulan ini (dan biaya tetap, bila ada).
2. Isi alat bersama (lampu lorong, pompa air) — dibagi sama rata.
3. Isi alat tiap kamar: nama, watt, jumlah, jam pakai per hari.
4. Klik **Hitung pembagian** → tabel jumlah yang dibayar tiap kamar, persentase, selisih dibanding bagi rata, dan tombol **Salin untuk grup WhatsApp**.

Kamar bisa ditambah/dihapus, alat bisa ditambah/dihapus. Jumlah seluruh kamar selalu **tepat sama** dengan total tagihan (pembulatan memakai metode *largest remainder*).

### Cara menghitung

| Langkah | Rumus |
|---|---|
| Pemakaian alat | `watt × jumlah × jam/hari × hari ÷ 1000` = kWh/bulan |
| Pemakaian bersama | total kWh alat bersama ÷ jumlah kamar |
| Biaya tetap | dibagi sama rata |
| Sisa tagihan | dibagi sebanding dengan kWh tiap kamar (sendiri + bagian bersama) |

Data contoh (4 kamar, total Rp 520.000) ada di `data/sample.php`.

## Cara menjalankan

Kebutuhan: **PHP 8.0 atau lebih baru** (dicoba pada PHP 8.3 dan 8.5). Tanpa database, tanpa Composer, tanpa login.

```bash
git clone <URL-REPOSITORI-ANDA>
cd pembagi-listrik-kos
php -S localhost:8000
```

Buka <http://localhost:8000>. Halaman langsung menampilkan contoh hasil; ubah isian lalu klik **Hitung pembagian**.

Alternatif: salin folder ini ke `htdocs` (XAMPP/Laragon) atau ke hosting PHP mana pun, lalu buka `index.php`.

## Pengujian

```bash
php tests/test.php
```

Menguji perhitungan (jumlah selalu pas, pembagian rata saat tanpa pemakaian, area bersama), validasi input, dan parsing format rupiah.
Hasil terakhir: **19 lulus, 0 gagal**.

## Struktur proyek

```
index.php            halaman + form + tampilan hasil
src/Calculator.php   logika parsing, validasi, dan perhitungan
data/sample.php      data contoh
assets/style.css     tampilan (responsif, mendukung mode gelap)
assets/app.js        tambah/hapus kamar & alat, tombol salin
tests/test.php       tes otomatis tanpa framework
docs/                bukti tampilan (desktop & mobile)
```

## Keamanan & batasan

- Semua keluaran di-escape (`htmlspecialchars`); input divalidasi di sisi server (rentang watt, jam, jumlah, total).
- Tidak ada data yang disimpan di server; setiap perhitungan hanya berlaku selama permintaan itu.
- Hasil adalah **estimasi** dari data yang dimasukkan, bukan pengukuran meteran. Akurasi bergantung pada kejujuran perkiraan jam pakai.

## Bukti fitur berjalan

| Desktop | Mobile |
|---|---|
| ![desktop](docs/bukti-desktop.png) | ![mobile](docs/bukti-mobile.png) |

## Penggunaan LLM

Proyek ini dibuat dengan bantuan Claude (Anthropic). Salinan sesi chat yang digunakan ada di `docs/sesi-chat.md`.