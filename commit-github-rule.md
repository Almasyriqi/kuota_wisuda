# Aturan & Standar Commit Git (Conventional Commits)

Dokumen ini berisi panduan dan standar penulisan pesan commit (*commit message*) untuk menjaga kelancaran kolaborasi, kerapian riwayat (*history*) repositori, serta mempermudah otomatisasi *changelog*.

---

## 1. Format Penulisan

Format standar pesan commit yang digunakan adalah:

```text
<type>(<scope>): <description>

[body]

[footer]
```

### Elemen Utama:
- **`type`** *(Wajib)*: Kategori dari perubahan yang dilakukan.
- **`scope`** *(Opsional)*: Modul atau komponen aplikasi yang terpengaruh (misal: `auth`, `api`, `ui`, `db`).
- **`description`** *(Wajib)*: Ringkasan singkat mengenai perubahan (gunakan kalimat imperatif, huruf kecil, tanpa titik di akhir).
- **`body`** *(Opsional)*: Penjelasan lebih mendalam mengenai alasan dan detail perubahan.
- **`footer`** *(Opsional)*: Informasi breaking changes atau rujukan nomor issue/ticket (misal: `Fixes #123`).

---

## 2. Daftar Tipe Commit (`type`)

### Tipe Utama
| Tipe | Deskripsi | Contoh |
| :--- | :--- | :--- |
| **`feat`** | Menambahkan fitur baru ke aplikasi | `feat(auth): add login with google oauth` |
| **`fix`** | Memperbaiki bug atau kesalahan logika | `fix(dashboard): resolve chart rendering glitch` |
| **`chore`** | Tugas rutin/konfigurasi tanpa mengubah kode aplikasi/tes | `chore(deps): update bootstrap to v5.3.2` |

### Tipe Pendukung
| Tipe | Deskripsi | Contoh |
| :--- | :--- | :--- |
| **`docs`** | Perubahan pada dokumentasi (README, Wiki, komentar) | `docs: update installation guide in readme` |
| **`style`** | Format kode (spasi, titik koma, indentasi) tanpa ubah logika | `style(user): fix code indentation` |
| **`refactor`** | Restrukturisasi kode tanpa mengubah perilaku/fitur | `refactor(services): simplify crypto price calculation` |
| **`perf`** | Peningkatan performa dan optimasi kode | `perf(db): optimize user query execution time` |
| **`test`** | Menambah atau memperbarui file pengujian (*unit test*) | `test(auth): add test cases for login validation` |
| **`build`** | Perubahan pada sistem build atau *external dependencies* | `build: update composer.json dependencies` |
| **`ci`** | Perubahan pada skrip CI/CD (GitHub Actions, GitLab CI) | `ci: configure automated build workflow` |

### Tipe Kustom / Kebutuhan Khusus
| Tipe | Deskripsi | Contoh |
| :--- | :--- | :--- |
| **`db`** | Perubahan skema database, migrasi, atau *seeder* | `db: add status column to inventory table` |
| **`ui`** | Perubahan atau perbaikan tampilan visual | `ui: update primary color to #20288e` |
| **`revert`** | Mengembalikan (revert) commit sebelumnya | `revert: undo commit 4a8b2c1` |

---

## 3. Praktik Terbaik (Best Practices)

1. **Gunakan Kalimat Imperatif / Perintah pada Deskripsi:**
   - ✅ `feat: add user registration`
   - ❌ `feat: added user registration` / `feat: adds user registration`
2. **Singkat dan Jelas:** Usahakan deskripsi tidak lebih dari 50–72 karakter.
3. **Commit Terpisah (Atomic Commits):** Jangan menggabungkan banyak jenis perubahan dalam satu commit. Buat commit terpisah untuk tiap fitur, perbaikan bug, atau dokumentasi.
4. **Gunakan Huruf Kecil:** Hindari kapitalisasi berlebihan pada bagian `type` dan `description`.

---

## 4. Contoh Penggunaan Lengkap

### Commit Sederhana
```bash
git commit -m "feat(inventory): add asset filter by status"
git commit -m "fix(auth): fix password reset link expiration"
git commit -m "chore: add .env.example file"
```

### Commit dengan Detail (Body & Breaking Changes)
```text
feat(api): migrate endpoint to v2

Breaks compatibility with v1 mobile app clients.
All response formats now strictly follow JSON:API standard.

BREAKING CHANGE: /api/v1/assets is deprecated, use /api/v2/assets instead.
```
