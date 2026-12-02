# Architecture & Execution

Fase: saat mendesain modul dan menulis kode.

## Deep Modules & Inline Execution
- Desain modul **deep**: interface kecil dan sederhana, logika kompleks tersembunyi di dalam. Hindari banyak modul dangkal yang hanya meneruskan panggilan.
- Eksekusi **inline** di sesi aktif.
- **Dilarang** menyalakan subagent per task kecil atau memaksa `git worktree` untuk task biasa: boros token dan bisa merusak `.env` lokal.

## Pragmatic TDD (bukan dogmatis)
- **Wajib Red-Green-Refactor** untuk: business logic inti, kalkulasi, auth/izin akses, pemrosesan data/API, dan **setiap bugfix** (tulis test yang gagal dan mereproduksi bug, baru perbaiki).
- **Cukup typecheck + smoke/integration check** untuk: glue code, konfigurasi, CRUD/UI sederhana.

## Backend Security Baseline
- Validasi semua input eksternal di boundary (Zod/schema). Jangan percaya data dari client, webhook, atau query string.
- Jangan pernah membocorkan secret/env ke client bundle atau git. Hanya variabel yang memang publik yang boleh berprefiks publik (mis. `NEXT_PUBLIC_`). `.env*` masuk `.gitignore`.
- Terapkan pengecekan auth/RLS di **setiap endpoint yang mengubah data**, bukan hanya di UI.

## Anti-Collision & Kolaborasi Skill
`tumpukanfull` **tidak** mengatur art direction, font, copywriting, animasi, atau FigCraft.

| Situasi | Delegasikan ke |
|---|---|
| Milestone menyentuh lapisan antarmuka/halaman web | `akhirdepan` — sertakan kontrak tipe/API yang sudah terkunci |
| React/Next.js: performa server, data fetching, bundle | `vercel-react-best-practices` |
| Komponen reusable kompleks (compound, API komponen) | `vercel-composition-patterns` |
| Audit biaya/caching di Vercel | `vercel-optimize` |
| Rilis/deploy | `deploy-to-vercel` |

Skill tujuan memegang keputusan di domainnya; `tumpukanfull` tidak menimpanya.
