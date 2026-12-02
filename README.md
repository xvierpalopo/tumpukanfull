# tumpukanfull v1.0

Skill global untuk perencanaan full-stack, arsitektur, backend, debugging, dan orkestrasi milestone. Satu sumber, dipakai bersama oleh **Antigravity** dan **Claude Code**.

## Struktur
```
tumpukanfull/
├── SKILL.md                              # entry point (< 90 baris)
├── README.md
├── .gitignore
└── references/
    ├── grilling-and-planning.md          # triage, grilling, GLOSSARY/PLAN, contract-first
    ├── architecture-and-execution.md     # deep modules, TDD, security, delegasi skill
    └── verification-and-debugging.md     # checkpoint, debugging loop, HANDOFF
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
- UI/visual → `akhirdepan`
- React/Next.js/Vercel → `vercel-react-best-practices`, `vercel-composition-patterns`, `vercel-optimize`, `deploy-to-vercel`
