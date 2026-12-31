---
name: github-push
description: Jalankan saat CEO Reyno meminta push, commit, atau upload kode ke GitHub.
---
# Plugin: GitHub Push (Penanggung Jawab: Nadia Putri)
1. Cek status perubahan: `git status`
2. Pastikan tidak ada file `.env`, API key, atau secret yang ikut ter-stage.
3. Tambahkan perubahan: `git add .`
4. Buat pesan commit yang jelas dan singkat: `git commit -m "<ringkasan perubahan>"`
5. Push ke branch aktif (default `main`): `git push origin main`
6. Laporkan URL/branch yang berhasil di-push ke CEO Reyno.
