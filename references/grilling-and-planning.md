# Grilling & Planning

Fase: sebelum menulis kode. Pilih mode dulu (auto-triage), jangan over-engineer task kecil.

## Auto-Triage

**Sebelum grilling (kedua mode):** riset lewat `ingatindong` (recall memori proyek, `xerj_def`/`xerj_references`/`xerj_search`); baru tanya user hal yang tetap tak terjawab.

### Mode Ringkas — fitur kecil / bugfix / refactor
1. **Grilling cepat, 1 putaran:** maksimal 3–5 pertanyaan tajam, hanya untuk menutup asumsi berbahaya (data hilang, auth, perubahan perilaku publik). Jangan tanya hal yang bisa dibaca dari kode.
2. **Rencana 4–6 baris di chat.** Tanpa file dokumen.
3. **Eksekusi langsung.**
4. **1 kali verifikasi akhir** (lihat `verification-and-debugging.md`).

### Mode Arsitektur Penuh — aplikasi baru / fitur lintas layer
1. **Grilling terarah, maksimal 2 putaran.** Satu blok pertanyaan ringkas per putaran.
2. **Anti-Assumption Playback:** rangkum pemahaman dalam beberapa baris (tujuan, aktor, data inti, batasan) dan minta persetujuan user sebelum lanjut. Jangan menulis kode sebelum disetujui.
3. **Tulis 2 file tipis di repo:**
   - `docs/GLOSSARY.md` — istilah domain (satu istilah = satu arti) supaya nama variabel, file, tabel, dan chat konsisten dan hemat token.
   - `docs/PLAN.md` — daftar Milestone berbentuk **Tracer-Bullet Vertical Slices**: tiap milestone menembus tipis dari **DB → API → UI** dan bisa didemokan sendiri. Bukan layer-per-layer (semua DB dulu, lalu semua API).
4. Eksekusi per milestone; gate verifikasi di akhir tiap milestone.
5. **Prosa untuk manusia** (`README.md`, docs pengguna): lewat skill `manusiakan` bila aktif; `GLOSSARY.md`/`PLAN.md` tetap ringkas dan teknis.

## Contract-First Rule

Sebelum coding UI atau memparalelkan kerja, **kunci dulu**:
- skema database (tabel, kolom, constraint, indeks, kebijakan RLS),
- kontrak API (route, method, request/response, kode error),
- tipe data bersama (TypeScript + Zod; satu sumber kebenaran, tipe diturunkan dari skema Zod).

Frontend dan backend hanya boleh bergantung pada kontrak ini. Perubahan kontrak di tengah jalan = berhenti, update kontrak dulu, baru lanjut.
