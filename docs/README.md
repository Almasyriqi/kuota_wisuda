# Dokumentasi Kuota Wisuda

Indeks dokumentasi teknis aplikasi **Kuota Wisuda**. Seluruh isi dokumen di
folder ini ditulis berdasarkan analisis kode sumber yang berjalan saat ini
(bukan spekulasi), termasuk mendokumentasikan fitur yang belum lengkap agar
menjadi backlog yang jelas.

| Dokumen | Isi |
|---|---|
| [SRS.md](./SRS.md) | Software Requirement Specification — kebutuhan fungsional, non-fungsional, aturan bisnis, dan known gaps |
| [FEATURES.md](./FEATURES.md) | Daftar fitur per modul beserta status implementasinya |
| [FLOWMAP.md](./FLOWMAP.md) | Flow map (diagram Mermaid) untuk navigasi, proses bisnis, dan ER diagram |
| [USER_MANUAL.md](./USER_MANUAL.md) ([PDF](./USER_MANUAL.pdf)) | Manual pengguna bergambar (screenshot) untuk tiap fitur, digenerate otomatis dengan Playwright |

Untuk cara instalasi dan menjalankan project, lihat [README.md](../README.md)
di root repository.

`USER_MANUAL.pdf` dirender dari `USER_MANUAL.md` memakai engine proyek
md-pdf (R-Project). Setelah manual atau screenshot berubah, render ulang dari
root repo md-pdf:

```bash
python scripts/render_manual_pdf.py --source ../kuota_wisuda/docs/USER_MANUAL.md \
    --title "Manual Pengguna" --subtitle "Kuota Wisuda" --product kuota-wisuda-manual
```
