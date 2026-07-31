# Wiki project status

> Snapshot of the authoring tree and live GitHub wiki.  
> Updated: **2026-07-31**  
> Live site: https://github.com/z88dk/z88dk/wiki  
> Live git: https://github.com/z88dk/z88dk.wiki.git  

---

## Live tip

| Field | Value |
|-------|--------|
| **HEAD** | `4ccaa29` — *Wiki: STATUS live tip after #3039 ndos doc publish* |
| Prior | `99ebf85` classic ZX/ZXN/CPC `-lndos` docs; `6903ba5` RC2014 Using-Z88DK |
| Publish mode | `OVERLAY_ALL=1` (every draft content page over archive base) |
| Integrity | **295 / 295** original basenames retained; **0** missing |

---

## Counts (authoring tree `wiki/`)

| Kind | Count | Notes |
|------|------:|-------|
| Live-style content pages (export) | ~319 | 295 archive basenames + ~24 new |
| `draft:verified` | ~49 | Spine, tools, key platforms, maths |
| `draft:imported` | ~271 | Body still mostly original wiki text; one-line header only |
| Formal STUB pages | 0 | |
| Multi-line archive banners | 0 | Single-line `<!-- draft:… -->` only |

Design / meta (not published as wiki pages): `STRUCTURE`, `PLAN`, `STATUS`, `COMPLETION`, `PUBLISH`, `VERIFICATION`, `_meta/*`, `scripts/*`, `_archive/*`.

---

## Done (this programme)

| Area | Outcome |
|------|---------|
| **Structure** | Dual audience; clusters under `learning/`, `tools/`, `libraries/`, `platforms/`, … |
| **Spine** | Home, install lead, Getting-Started, Compilers, headers map, Newlib overview, tools hub |
| **Tools** | Live help + READMEs; **methodology** from z88dk-tooling (ticks TIMER/hotspots/A/B, nm, dis, copt, …) |
| **Platforms** | Newlib hardware pages; changelog smoke notes (hector, agon, ncboot, rc2014 8085, cpm 8085 maths, …) |
| **Maths** | Math16 / Math32 pages + 8085 smoke |
| **Integrity** | Full `_archive/z88dk.wiki-original/`; sidecars for rewrites; export/restore scripts |
| **Publish** | Live on GitHub wiki (feilipu `gh` auth) |
| **Header hygiene** | One-line draft comments; graphics under page tops |

---

## Open / next

| Priority | Work |
|----------|------|
| Done 2026-07-31 | z80asm CLI/directives/preprocessor sync; Classic maths 8085 notes; Platform matrix graphics refresh |
| Done 2026-07-31 | Examples hub, Troubleshooting, Disk-and-Files, Load-and-Run (recipes smoke-tested) |
| Done 2026-07-31 | FatFs: `z88dk-lib +target` package list verified (link templates on Disk-and-Files / FatFs page) |
| Medium | SMS newlib `_stdout` product/doc follow-up |
| Low | Mass STE rewrite of remaining imported platforms/examples |
| Done product (`cbab26d9e4`) | Classic `+zx` / `+zxn` classic / `+cpc`: default `-lndos` so `writebyte` links (#3039) |

Detail: [PLAN.md](PLAN.md) · [VERIFICATION.md](VERIFICATION.md) · [_meta/CHANGELOG-AUDIT.md](_meta/CHANGELOG-AUDIT.md).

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

---

## Source of truth

1. Running tools and code in the z88dk tree  
2. In-tree READMEs / man pages  
3. `changelog.txt` (incomplete checklist)  
4. Live wiki text (now largely our draft)  
5. Skills: `ste-writing`, `z88dk-tooling`, `z88dk` (8085-skills)  
