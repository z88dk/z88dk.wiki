# Wiki project status

> Snapshot of the authoring tree and related published wikis.  
> Updated: **2026-07-31** (session handoff)  
> z88dk live: https://github.com/z88dk/z88dk/wiki · git `z88dk.wiki`  
> RC2014 live: https://github.com/RC2014Z80/RC2014/wiki · git `RC2014.wiki`  

---

## Live tips

| Wiki | HEAD | Notes |
|------|------|--------|
| **z88dk** | **`b5fa1b3`** | Dead internal links fixed (0 remaining on audit); prior content through STATUS/maths/hubs |
| **RC2014** | **`348c0c8`** | STE topic intros on Home sections; prior **`21762f2`** Using-* link/direction fixes |

| Field | Value |
|-------|--------|
| z88dk publish mode | `OVERLAY_ALL=1` |
| z88dk integrity | **295 / 295** original basenames; **0** missing |
| Tool smoke id | `25141-6b30e0885e-20260716` |
| Authoring | `/home/phillip/Z80/z88dk/wiki/` |
| RC2014 clone | `/home/phillip/Z80/RC2014-wiki/` (local working copy) |

---

## Counts (z88dk authoring `wiki/`)

| Kind | Count | Notes |
|------|------:|-------|
| Live export total | ~326 | 295 archive + new hubs/pages |
| Mid-user hubs | 4+ | Examples, Troubleshooting, Disk-and-Files, Load-and-Run, Glossary |
| Platform ref cards | newlib + CPM + ZX/ZXN | cfg-backed |
| Internal dead links (post-`b5fa1b3`) | **0** | Audit after dokuwiki/LIBRARY fixes |

Design meta (local; not all published as user pages): `STRUCTURE`, `PLAN`, `STATUS`, `COMPLETION`, `PUBLISH`, `VERIFICATION`, `_meta/*`, `scripts/*`, `_archive/*`.

---

## Done — z88dk wiki

### Structure and spine
| Area | Outcome |
|------|---------|
| Dual audience | New-user path + experienced entry on Home |
| Install | STE procedures; full OS/build detail kept |
| Glossary | Target, CLIB, classic/newlib, CRT, subtype, … |
| Introduction | **Newlib only** (not classic intro) |

### Mid-user hubs
| Page | Role |
|------|------|
| Examples | 12 smoke-tested recipes |
| Troubleshooting | Env, classic/newlib, link errors |
| Disk and files | ndos/FS, FCB, FatFs; z88dk-lib list verified |
| Load and run | Packaging for zx/zxn/cpm/sms/rc2014/hbios |

### Experienced reference
| Area | Outcome |
|------|---------|
| z80asm | CLI, env, input-format, expressions verified |
| Platforms | Ref cards; **+zx ≠ +zxn**; CPM classic vs newlib |
| #3039 | Product default `-lndos`; platforms updated |
| Dead links | Bulk rewrite; Sam Coupe rename; LIBRARY `%28`/`%29` |

### Maths
| Library | Role |
|---------|------|
| **math32** | Full IEEE-754 single **main** (small non-normal/rounding exceptions) |
| **math16** | **Adjunct**; needs full main lib for stdio |
| Classic-8080 | 8085 products only for math32/math16 |

---

## Done — RC2014 wiki (related)

| Commit | Work |
|--------|------|
| **`348c0c8`** | STE intros: Introduction, Electronics, Assembly-Instructions, Operation, Appendix; Home section links |
| **`21762f2`** | Using-Basic/CPM/RomWBW/SCM/TASM/Z88DK: dead URLs + align with z88dk (`+hbios` vs subtype, tree paths, maths roles) |

Sources used for topic intros: **rc2014.co.uk**, **z80kits.com** (orientation only — shops stay canonical).  
Local mirror of Using-Z88DK: `wiki/external/RC2014-Using-Z88DK.md`.

---

## Open / next

| Priority | Work |
|----------|------|
| Medium | SMS newlib `_stdout` — product and/or stronger doc when fixed |
| Low | On-demand STE / ref cards for more z88dk platforms |
| Low | External HTTP link probe (optional; internal wiki links clean) |
| Optional | FatFs hardware app demo |
| Optional | Further RC2014 wiki pages beyond Home topics / Using-* |

**Not planned as mass work:** full STE of all historical z88dk Platform—*; full appmake 88-target encyclopedia.

---

## Source of truth

1. z88dk tree + live tool help + `lib/config`  
2. RC2014: rc2014.co.uk, z80kits.com, RomWBW/RC2014 GitHub  
3. Skills: `ste-writing`, `z88dk-tooling`, `z88dk`  

Detail: `PLAN.md` · `PUBLISH.md` · local `wiki_docs_handoff.md` · `/home/phillip/Z80/HANDOFF.md`

---

## Re-publish (z88dk)

```bash
cd /home/phillip/Z80/z88dk/wiki
INCLUDE_ORIGINALS=0 OVERLAY_ALL=1 ./scripts/export-flat-wiki.sh ./_export/wiki-flat-publish
cd _export/z88dk.wiki-publish
git fetch origin && git reset --hard origin/master
rsync -a --include='*.md' --exclude='*' ../wiki-flat-publish/ ./
rm -f EXPORT-REPORT.txt
git add -A && git commit -m "…" && git push origin master
```

## Re-publish (RC2014 wiki)

```bash
cd /home/phillip/Z80/RC2014-wiki
# edit pages, then:
git add -A && git commit -m "…" && git push origin master
```
