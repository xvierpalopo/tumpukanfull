# tumpukanfull v1.1

Skill global untuk perencanaan full-stack, arsitektur, backend, debugging, dan orkestrasi milestone. Satu sumber, dipakai bersama oleh **Antigravity** dan **Claude Code**.

## Struktur
```
tumpukanfull/
├── SKILL.md                              # entry point (± 50 baris)
├── README.md
├── .gitignore
└── references/
    ├── grilling-and-planning.md          # triage, grilling, GLOSSARY/PLAN, contract-first
    ├── architecture-and-execution.md     # deep modules, TDD, security, delegasi skill
    └── verification-and-debugging.md     # checkpoint, debugging loop, memori (ingatindong) & HANDOFF fallback
```

## Sinkronisasi Antigravity ↔ Claude Code
Sumber tunggal ada di folder Antigravity; Claude Code hanya membaca lewat symlink (tidak ada salinan fisik).

- Sumber: `~/.gemini/config/skills/tumpukanfull/`
- Symlink: `~/.claude/skills/tumpukanfull` → sumber di atas

Membuat ulang symlink:
```sh
ln -sfn ~/.gemini/config/skills/tumpukanfull ~/.claude/skills/tumpukanfull
```
Edit file di folder sumber; kedua tool langsung melihat perubahannya.

## Clone di mesin lain
```sh
git clone https://github.com/xvierpalopo/tumpukanfull.git ~/.gemini/config/skills/tumpukanfull
ln -sfn ~/.gemini/config/skills/tumpukanfull ~/.claude/skills/tumpukanfull
```

## Kolaborasi dengan skill lain
Peta routing hanya ada di bagian Anti-Collision `SKILL.md` (`akhirdepan`, `visualkan`, `ingatindong`, `manusiakan`, skill Vercel); tidak diduplikasi di sini.

## Changelog
- **v1.1:** dedup blok `ponytail` dan Anti-Collision (satu peta routing di `SKILL.md`); `ingatindong` (XERJ) jadi memori lintas sesi dan riset codebase, `docs/HANDOFF.md` jadi fallback; hook `manusiakan` untuk README/docs; catatan jumlah baris diperbaiki.
