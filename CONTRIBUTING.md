# Contributing Guide: Sistem Pemesanan & Penjadwalan Vendor MyDream Organizer

Stack: Laravel (PHP) untuk web/API, Flutter (Dart) untuk mobile, MySQL untuk database.

## 📌 Branch Convention
Format: `<type>/<tiket>-<deskripsi-singkat>` (nomor tiket opsional)

| Type | Kegunaan | Contoh |
|------|----------|--------|
| `feature/` | Fitur baru | `feature/12-client-dashboard` |
| `fix/` | Perbaikan bug | `fix/rundown-timeline` |
| `hotfix/` | Darurat di production | `hotfix/login-down` |
| `refactor/` | Refactor kode | `refactor/booking-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Pengujian | `test/vendor-booking` |
| `chore/` | Pemeliharaan | `chore/update-deps` |

Aturan: huruf kecil, gunakan `-` (bukan spasi/underscore), maksimal 50 karakter.

- ✅ `feature/15-vendor-availability`
- ❌ `Fitur_Vendor Baru`

## 📝 Commit Convention
Format: `<type>(<scope>): <subject>`

Type: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

Scope yang disarankan: `auth`, `client`, `vendor`, `admin`, `booking`, `chat`, `mobile`

| ✅ Benar | ❌ Salah |
|---------|---------|
| `feat(vendor): add availability form` | `update vendor` |
| `fix(auth): resolve login failure on expired session` | `Fix bug login.` |
| `docs(readme): update installation steps` | `wip` |

Aturan:
- Subject huruf kecil, imperative mood, tanpa titik di akhir.
- Subject maksimal 50 karakter; seluruh header maksimal 72 karakter.
- Body dipisahkan satu baris kosong. Referensi issue: `Closes #12`.

## 🔀 Pull Request
- Judul PR mengikuti format commit message.
- Ukuran PR di bawah 400 baris perubahan.
- Minimal 1 approval dari anggota lain.
- Wajib lolos CI (jika sudah dikonfigurasi).
- Digabung dengan **Squash and merge**.

Template deskripsi PR:

```markdown
## Deskripsi
## Perubahan
- [ ]
## Tipe Perubahan
- [ ] Bug fix
- [ ] Fitur baru
- [ ] Breaking change
## Checklist
- [ ] Test lulus
- [ ] Self-review
- [ ] Tidak ada konflik
## Referensi
Closes #
```

## 👀 Code Review
| Label | Arti |
|-------|------|
| `blocking:` | Harus diperbaiki sebelum merge |
| `nit:` | Saran kecil, opsional |
| `question:` | Butuh klarifikasi |
| `praise:` | Apresiasi |

Contoh: `blocking: validasi tanggal booking belum ada`

## ⚙️ Workflow
1. `git checkout main && git pull origin main`
2. `git checkout -b feature/12-client-dashboard`
3. Kerjakan dan commit secara atomik (satu commit, satu perubahan).
4. Jalankan `php artisan test` (web) atau `flutter test` (mobile).
5. `git push -u origin feature/12-client-dashboard`
6. Buat PR, tunggu review dan CI.
7. Squash and merge.
8. Hapus branch: `git checkout main && git pull && git branch -D feature/12-client-dashboard`

## 🚫 Yang Dilarang
- Push langsung ke `main`.
- Commit message tidak jelas (`wip`, `test`, `asdf`).
- Commit file `.env`, `vendor/`, `node_modules/`, `build/`, atau kredensial.
- Rebase branch yang sudah di-push dan dipakai orang lain.
