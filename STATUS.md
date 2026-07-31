# Wiki project status

> Snapshot of the authoring tree and live GitHub wiki.  
> Updated: **2026-07-31** (session handoff)  
> Live site: https://github.com/z88dk/z88dk/wiki  
> Live git: https://github.com/z88dk/z88dk.wiki.git  

---

## Live tip

| Field | Value |
|-------|--------|
| **HEAD** | **`c4a9a27`** — *Wiki: ZX page — math32 full main, math16 adjunct wording* |
| Prior (this session) | `9c9d2df` math32/math16 roles; `a321d8b` Classic-8080 8085 maths; `1197e95` Examples/Troubleshoot/Disk/Load-run; `a647013` newlib ref cards; `405c451` z80asm; `f6f44fb` install/glossary |
| Publish mode | `OVERLAY_ALL=1` (every draft content page over archive base) |
| Integrity | **295 / 295** original basenames retained; **0** missing |
| Tool smoke id | `25141-6b30e0885e-20260716` |

---

## Counts (authoring tree `wiki/`)

| Kind | Count | Notes |
|------|------:|-------|
| Live export total | ~325 | 295 archive + ~30 new pages |
| New hubs (this arc) | 4 | Examples, Troubleshooting, Disk-and-Files, Load-and-Run (+ Glossary earlier) |
| Platform ref cards | newlib + CPM + ZX/ZXN | cfg-backed CRT/CLIB/subtype |
| Formal STUB pages | 0 | |
| Multi-line archive banners | 0 | Single-line `<!-- draft:… -->` only |

Design / meta (not always published as user content): `STRUCTURE`, `PLAN`, `STATUS`, `COMPLETION`, `PUBLISH`, `VERIFICATION`, `_meta/*`, `scripts/*`, `_archive/*`. `STATUS` is exported when present in draft set.

---

## Done (programme + this session)

### Structure and spine
| Area | Outcome |
|------|---------|
| Dual audience | New-user path + experienced tool/platform entry on Home |
| Install | STE-style procedures; full OS/build detail kept |
| Glossary | Target, CLIB, classic/newlib, CRT, subtype, tools, … |
| Introduction | Explicit **newlib only** (not classic intro) |

### Mid-user task layer (2026-07-31)
| Page | Role |
|------|------|
| [Examples](https://github.com/z88dk/z88dk/wiki/Examples) | 12 smoke-tested recipes from `examples/` + packaging outputs |
| [Troubleshooting](https://github.com/z88dk/z88dk/wiki/Troubleshooting) | Env, classic/newlib, link errors, target mix-ups |
| [Disk and files](https://github.com/z88dk/z88dk/wiki/Disk-and-Files) | Classic ndos/FS, newlib FCB, FatFs; `z88dk-lib` list verified |
| [Load and run](https://github.com/z88dk/z88dk/wiki/Load-and-Run) | Post-appmake artefacts for zx/zxn/cpm/sms/rc2014/hbios |

### Experienced reference
| Area | Outcome |
|------|---------|
| z80asm | CLI, env, input-format, expressions verified vs `-h` / CHANGES / smoke; old-manual kept historical |
| Platforms | Reference cards: **+zx** / **+zxn** (strict separation), **+cpm** classic vs newlib, hbios, rc2014, scz180, yaz180, z180, z80/embedded, sms |
| #3039 writebyte | Product `cbab26d9e4` default `-lndos`; wiki platforms updated |
| Home history link | Pre-rewrite revisions via GitHub wiki History |

### Maths (roles clarified)
| Library | Documented role |
|---------|-----------------|
| **math32** | **Full** IEEE-754 single main library (small exceptions: non-normals, minor rounding) — **not** an adjunct |
| **math16** | **Adjunct** half-float; needs a full main lib for stdio |
| Classic-8080 | 8085: math32_8085 / math16_8085; **no** 8080 products for those |

### Integrity and publish
| Area | Outcome |
|------|---------|
| Archive | `_archive/z88dk.wiki-original/` (295 pages @ pre-rewrite `286344e`) |
| Export | `OVERLAY_ALL=1`; missing_originals=0 |
| Auth | feilipu `gh` for `z88dk.wiki` push |

---

## Open / next

| Priority | Work |
|----------|------|
| Medium | SMS newlib `_stdout` — product and/or stronger doc when fixed |
| Low | Mass STE of remaining ~imported platforms/examples (on demand only) |
| Low | More platform ref cards only for high-traffic machines |
| Optional | FatFs full hardware link demo (package list already verified) |
| Optional | Dead-link sweep; mark verified-as-of on more tool pages |

**Not planned as mass work:** full STE of all historical Platform—*; full appmake 88-target encyclopedia (target packaging lives on Load-and-Run + platform cards).

---

## Source of truth

1. Running tools and code in the z88dk tree  
2. `lib/config/*.cfg`, live `zcc +t -h`, `z88dk-z80asm -h`, bare `z88dk-ticks` / appmake  
3. In-tree READMEs / `src/z80asm/CHANGES.md`  
4. `changelog.txt` (incomplete checklist)  
5. Skills: `ste-writing`, `z88dk-tooling`, `z88dk` (8085-skills)  

Detail: [PLAN.md](PLAN.md) · [VERIFICATION.md](VERIFICATION.md) · [PUBLISH.md](PUBLISH.md) · local [wiki_docs_handoff.md](../wiki_docs_handoff.md)

---

## Re-publish recipe

```bash
cd /home/phillip/Z80/z88dk/wiki
INCLUDE_ORIGINALS=0 OVERLAY_ALL=1 ./scripts/export-flat-wiki.sh ./_export/wiki-flat-publish
cd _export/z88dk.wiki-publish
git fetch origin && git reset --hard origin/master
rsync -a --include='*.md' --exclude='*' ../wiki-flat-publish/ ./
rm -f EXPORT-REPORT.txt
git add -A && git commit -m "…" && git push origin master
```

Helper: `scripts/push-wiki-publish.sh` (after `gh auth login` if needed).
