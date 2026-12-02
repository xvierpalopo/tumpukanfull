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

## Cross-Session Handoff (`docs/HANDOFF.md`)
Bila konteks sesi mulai panjang, atau user berpindah antara Claude Code dan Antigravity, buat/perbarui `docs/HANDOFF.md`:
- status milestone,
- keputusan arsitektur terakhir,
- daftar file yang berubah,
- **1 langkah konkret berikutnya**.
