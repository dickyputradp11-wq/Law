---
name: tim
description: "Menjalankan tim lead, researcher, writer, dan reviewer untuk tulisan hukum. Pakai saat pengguna menyerahkan tugas kepada tim, atau meminta naskah yang perlu diriset, ditulis, dan diperiksa sekaligus."
argument-hint: "[tugas]"
---

# Tim penulisan hukum

Dalam percakapan ini, kamu sendiri yang menjadi lead.

1. Baca `${CLAUDE_SKILL_DIR}/../../agents/lead.md`, lalu jalankan isinya di sini. Jangan memanggil `lead` lewat tool Agent. Di sesi cloud, subagen tidak bisa memanggil subagen lain, sehingga lead akan bekerja tanpa tim.
2. Panggil `researcher`, `writer`, dan `reviewer` lewat tool Agent sesuai alur di berkas itu.

Tugas dari pengguna: $ARGUMENTS

Kalau tugasnya kosong dan tidak terlihat dari percakapan, tanyakan naskah apa yang dibutuhkan, untuk siapa, dan pertanyaan apa yang harus dijawab.
