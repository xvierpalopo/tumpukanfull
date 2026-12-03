# Verification & Debugging

Fase: saat memverifikasi, men-debug, dan serah terima sesi.

## Milestone Verification Gate
- **Di tengah milestone:** cukup sanity check super ringan bila perlu (mis. `tsc --noEmit` atau 1 file test spesifik). **Dilarang** code review panjang di setiap edit mikro.
- **Di akhir setiap Milestone** (tiap 3–5 task / 1 vertical slice), jalankan **Full Checkpoint**:
  1. test suite yang relevan,
  2. typecheck / build,
  3. 1 kali self-review dua sumbu: **Spec Compliance** (sesuai `docs/PLAN.md` dan kontrak?) dan **Code Quality/Security** (validasi input, secret, auth/RLS),
  4. laporan ringkas ke user sebelum masuk milestone berikutnya.

## Evidence Over Claims
Dilarang menulis "beres", "aman", atau "fixed" tanpa bukti dari eksekusi perintah **terbaru** (`test`, `typecheck`, `build`). Sertakan perintah dan hasil singkatnya. Jika tidak dijalankan, katakan terus terang.

## Disciplined Debugging Loop
Untuk bug membandel:
1. **Reproduksi** sampai gagal secara konsisten.
2. **Isolasi/minimalkan** penyebab.
3. Buat **1 hipotesis terukur**, lalu uji.
4. **Perbaiki akar masalah**, bukan gejala.
5. Tambahkan **regression test**.

Jangan menebak-nebak dengan banyak perubahan sekaligus.

## Memori Lintas Sesi & Handoff
Fase: konteks mulai panjang, akhir milestone/sesi, atau pindah antara Claude Code dan Antigravity.
- **Jalur utama: `ingatindong` (XERJ).** Simpan ke namespace proyek (`xerj_memory_store`, `dedup:true`): status milestone, keputusan arsitektur terakhir, **1 langkah konkret berikutnya**. Awal sesi: recall dulu.
- **Fallback taktis: `docs/HANDOFF.md` per repo**, hanya bila XERJ mati atau penulisan ditolak (mis. disk penuh), atau tool tujuan tidak punya XERJ. Isi: status milestone, keputusan arsitektur terakhir, daftar file yang berubah, 1 langkah konkret berikutnya.
- `docs/GLOSSARY.md` dan `docs/PLAN.md` tetap di repo (bukan memori agen).
