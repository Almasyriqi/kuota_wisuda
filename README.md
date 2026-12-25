<div align="center">

<img src="./docs/assets/banner.svg" alt="Kuota Wisuda: kelola kuota peserta wisuda per gelombang dan program studi" width="100%">

Aplikasi web untuk membagi kuota peserta wisuda ke tiap program studi,
<br>
dengan sisa kuota setiap gelombang yang dihitung otomatis.

![PHP 8.1+](https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel 10](https://img.shields.io/badge/Laravel-10-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Playwright](https://img.shields.io/badge/E2E-Playwright-2EAD33?style=for-the-badge)

**[Fitur](#-fitur)** ·
**[Tampilan](#-tampilan)** ·
**[Cara Kerja](#-cara-kerja)** ·
**[Instalasi](#-instalasi)** ·
**[Pengujian](#-pengujian)** ·
**[Dokumentasi](#-dokumentasi)**

</div>

---

## ✨ Fitur

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎓 Gelombang Wisuda</h3>
      Buat dan ubah gelombang wisuda lengkap dengan tanggal, jenis (offline atau online), dan total kuota. Nomor gelombang diisi otomatis.
    </td>
    <td width="50%" valign="top">
      <h3>📊 Kuota Prodi</h3>
      Bagikan kuota gelombang ke tiap program studi. Input yang melebihi sisa kuota ditolak, dan sisa kuota dihitung ulang setiap kali disimpan.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏫 Jurusan</h3>
      Kelola data jurusan, lalu buka daftar program studi miliknya langsung dari tabel.
    </td>
    <td width="50%" valign="top">
      <h3>📚 Program Studi</h3>
      Kelola program studi di bawah tiap jurusan, dengan pilihan jenjang D3, D4, dan S2.
    </td>
  </tr>
</table>

## 📸 Tampilan

<div align="center">

<img src="./docs/screenshots/06-kuota-prodi-daftar.png" alt="Halaman alokasi kuota per program studi untuk Wisuda Ke-1" width="100%">

<em>Alokasi kuota per program studi dalam satu gelombang</em>

</div>

<br>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/02-wisuda-daftar.png" alt="Daftar gelombang wisuda beserta kuota dan sisa kuota">
      <br><em>Daftar gelombang wisuda</em>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/07-kuota-prodi-set-modal.png" alt="Form untuk mengatur kuota satu program studi">
      <br><em>Mengatur kuota prodi</em>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/08-jurusan-daftar.png" alt="Daftar jurusan">
      <br><em>Daftar jurusan</em>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/11-prodi-daftar.png" alt="Daftar program studi dalam satu jurusan">
      <br><em>Daftar program studi</em>
    </td>
  </tr>
</table>

Panduan bergambar untuk setiap fitur ada di [Manual Pengguna](./docs/USER_MANUAL.md).

## 🔄 Cara Kerja

```mermaid
flowchart LR
    A([Buat gelombang<br/>dan total kuota]) --> B[Pilih prodi,<br/>isi kuota]
    B --> C{Melebihi<br/>sisa kuota?}
    C -->|Ya| D[Ditolak,<br/>isi ulang]
    D --> B
    C -->|Tidak| E[Alokasi disimpan]
    E --> F[Sisa kuota<br/>dihitung ulang]
    F -->|Prodi berikutnya| B
```

> [!IMPORTANT]
> Mengubah total kuota sebuah gelombang akan mengembalikan **semua alokasi prodi di gelombang itu menjadi 0**. Tentukan total kuota terlebih dahulu sebelum membaginya.

Alur lengkap setiap modul tersedia di [Flow Map](./docs/FLOWMAP.md).

## 🚀 Instalasi

**Yang dibutuhkan**

- PHP 8.1 atau lebih baru, dengan ekstensi `mbstring`, `openssl`, `pdo_mysql`, `tokenizer`, `xml`, `ctype`, `json`, dan `bcmath`
- [Composer](https://getcomposer.org/)
- MySQL atau MariaDB
- Koneksi internet saat aplikasi dibuka, karena jQuery dan DataTables dimuat dari CDN

**1. Clone repository**

```bash
git clone https://github.com/Almasyriqi/kuota_wisuda.git
cd kuota_wisuda
```

**2. Install dependency PHP**

```bash
composer install
```

**3. Siapkan file environment**

```bash
cp .env.example .env
php artisan key:generate
```

**4. Atur database**

Buat database kosong, misalnya `kuota_wisuda`, lalu sesuaikan nilai berikut di file `.env`:

```env
APP_NAME="Kuota Wisuda"

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kuota_wisuda
DB_USERNAME=root
DB_PASSWORD=
```

**5. Buat tabel dan isi data contoh**

```bash
php artisan migrate --seed
```

Data contoh berisi 1 gelombang wisuda, 3 jurusan, dan 6 program studi.

**6. Jalankan aplikasi**

```bash
php artisan serve
```

Buka [http://localhost:8000](http://localhost:8000) di browser. 🎉

## 🧪 Pengujian

**Test Laravel**

```bash
php artisan test
```

**Test E2E dengan Playwright** (membutuhkan Node.js dan npm)

```bash
npm install
npx playwright install chromium
npm run test:e2e
```

> [!CAUTION]
> Test E2E berjalan pada database yang diatur di `.env`. Test ini menambahkan satu gelombang baru dan menimpa gambar di `docs/screenshots/`. Gunakan database terpisah yang sudah diisi data contoh.

## 📂 Struktur Data

| Model | Isi | Relasi |
|---|---|---|
| `Jurusan` | Data jurusan | Memiliki banyak `Prodi` |
| `Prodi` | Program studi dan jenjangnya | Milik satu `Jurusan` |
| `Gelombang` | Tanggal, jenis, total kuota, dan sisa kuota | Terhubung ke banyak `Prodi` |
| `gelombang_prodi` | Kuota satu prodi pada satu gelombang | Penghubung `Gelombang` dan `Prodi` |

Diagram ER lengkap ada di [Flow Map](./docs/FLOWMAP.md#6-entity-relationship-diagram).

## 📖 Dokumentasi

| Dokumen | Isi |
|---|---|
| 📘 [Manual Pengguna](./docs/USER_MANUAL.md) ([PDF](./docs/USER_MANUAL.pdf)) | Panduan bergambar untuk setiap fitur |
| 📋 [Daftar Fitur](./docs/FEATURES.md) | Fitur per modul beserta status implementasinya |
| 🔀 [Flow Map](./docs/FLOWMAP.md) | Diagram navigasi, proses bisnis, dan ER |
| 📐 [SRS](./docs/SRS.md) | Kebutuhan fungsional, non-fungsional, dan aturan bisnis |

## 📌 Status & Batasan

> [!WARNING]
> Aplikasi ini adalah project pembelajaran dan **tidak memiliki login**. Siapa pun yang bisa membuka alamatnya dapat mengubah data, jadi jangan dipasang di server publik.

- Data bisa ditambah dan diubah, tetapi fitur hapus belum tersedia.
- Nama jurusan dan program studi belum dicek duplikasinya.

Status setiap fitur tercatat di [Daftar Fitur](./docs/FEATURES.md).

## 📄 Lisensi

Project ini menggunakan framework Laravel yang open-sourced dengan lisensi [MIT](https://opensource.org/licenses/MIT).
