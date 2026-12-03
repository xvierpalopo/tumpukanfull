---
name: tumpukanfull
description: Use for full-stack planning, architecture, backend/API/database design, debugging, and milestone orchestration — new apps, cross-layer features, bugfixes, refactors, contract-first (schema/API/types) work, TDD decisions, verification checkpoints, and session handoff. Not for pure visual redesign, art direction, typography, copy, or animation (use akhirdepan). Works in Claude Code and Antigravity.
---

# tumpukanfull (v1.1)

Skill full-stack: rencana → kontrak → eksekusi → verifikasi. Hemat token, tanpa seremoni.

## Prinsip `ponytail` (selalu aktif)
- Ikuti mode `ponytail` (skill/plugin): perubahan terkecil yang utuh, YAGNI, reuse dulu, balasan padat; akhiri 1–2 baris: apa yang dilewati / risiko.

## Langkah 0 — Auto-Triage
- **Riset dulu, tanya belakangan:** recall memori proyek dan cari kode lewat `ingatindong` (XERJ) sebelum bertanya ke user.
- **Mode Ringkas** (fitur kecil, bugfix, refactor): 3–5 pertanyaan tajam maks → rencana 4–6 baris → eksekusi → 1 verifikasi akhir.
- **Mode Arsitektur Penuh** (app baru, fitur lintas layer): grilling maks 2 putaran → Anti-Assumption Playback → `docs/GLOSSARY.md` + `docs/PLAN.md` (milestone vertical slice DB → API → UI). Prosa `README.md`/docs pengguna → skill `manusiakan` (bila aktif).
- Ragu? Mulai dari Mode Ringkas; naik hanya jika menyentuh banyak layer.

## Aturan Inti
1. **Contract-First:** kunci skema DB, kontrak API, dan tipe (TS/Zod) sebelum UI atau kerja paralel.
2. **Deep modules:** interface kecil, kompleksitas di dalam.
3. **Inline:** eksekusi di sesi aktif. Dilarang subagent per task kecil dan `git worktree` untuk task biasa.
4. **Pragmatic TDD:** Red-Green-Refactor wajib untuk logika inti, kalkulasi, auth, pemrosesan data/API, dan tiap bugfix. Selain itu cukup typecheck + smoke check.
5. **Security baseline:** validasi input di boundary, jangan bocorkan secret/env, auth/RLS di setiap endpoint mutasi.
6. **Evidence over claims:** tidak ada "beres/aman/fixed" tanpa output perintah terbaru.
7. **Gate hemat:** sanity ringan di tengah milestone; Full Checkpoint (test + typecheck/build + self-review Spec & Quality/Security) hanya di akhir milestone.

## Peta Progressive Disclosure (baca sesuai fase)
| Fase | Baca |
|---|---|
| Grilling, triage, `GLOSSARY.md`, `PLAN.md`, kontrak | `references/grilling-and-planning.md` |
| Desain modul, TDD, security, delegasi skill | `references/architecture-and-execution.md` |
| Checkpoint milestone, debugging, memori lintas sesi & handoff | `references/verification-and-debugging.md` |

Baca hanya file untuk fase saat ini; jangan memuat ketiganya sekaligus.

## Anti-Collision (tegas) — satu-satunya peta routing
- **`akhirdepan`** memiliki semua urusan visual: art direction, font, copy UI, animasi, FigCraft, desain halaman. Saat milestone menyentuh UI/halaman web, serahkan lapisan UI ke `akhirdepan` beserta kontrak tipe/API yang sudah terkunci. Jangan menimpa aturannya. Design system proyek (`CLAUDE.md`/`AGENTS.md`) menang atas keduanya.
- **`visualkan`** — aset 3D/visual/media (dipanggil lewat `akhirdepan`).
- **`ingatindong`** — memori lintas sesi/proyek dan riset codebase via XERJ. `docs/GLOSSARY.md` & `docs/PLAN.md` tetap di repo; `docs/HANDOFF.md` hanya fallback.
- **`manusiakan`** — prosa `README.md`/docs pengguna dan teks yang terdengar seperti AI.
- **`vercel-react-best-practices`** — performa server/fetching React/Next.js.
- **`vercel-composition-patterns`** — komponen reusable kompleks.
- **`vercel-optimize`** — audit biaya/caching Vercel.
- **`deploy-to-vercel`** — rilis/deploy.
- `vercel-react-view-transitions` tetap milik transisi UI; bukan wilayah skill ini.
- Skill ini hanya mengurus rencana, kontrak, backend, arsitektur, verifikasi, dan debugging.
