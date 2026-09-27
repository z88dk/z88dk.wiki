<!-- draft:verified | prev:Platform.original.md -->

# Platform index

Compile lines use `zcc +name` where `name` matches `lib/config/<name>.cfg`. Always confirm flags with `zcc +<target> -h`.

Word list for new users: [Glossary](Glossary). First compile without a real machine: [Getting started](Getting-Started) (`+cpm` / `+test`).

## I have this machine (start here)

| You have… | Open this page | Typical `zcc` | Config (separate) |
|-----------|----------------|---------------|-------------------|
| CP/M system or generic first binary | [Platform — CPM](Platform---CPM) | `+cpm` | `cpm.cfg` |
| ZX Spectrum **48/128** | [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) | **`+zx`** | **`zx.cfg`** |
| ZX Spectrum **Next** | [ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn) · classic narrative [Next](Platform---Sinclair-ZX-Spectrum-Next) | **`+zxn`** | **`zxn.cfg`** (not `zx.cfg`) |
| RC2014 / modular Z80 | [Platform — RC2014](Platform---RC2014) · external [Using Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK) | `+rc2014` | `rc2014.cfg` |
| RomWBW / HBIOS | [Platform — HBIOS](Platform---HBIOS) | `+hbios` | `hbios.cfg` |
| Amstrad CPC | [Platform — Amstrad CPC](Platform---Amstrad-CPC) | `+cpc` | `cpc.cfg` |
| MSX | [Platform — MSX](Platform---MSX) | `+msx` | `msx.cfg` |
| Bare Z80 / embedded | [Platform — Z80 embedded](Platform---Z80-Embedded) | `+z80` / `+embedded` | `z80.cfg` / `embedded.cfg` |

**`+zx` and `+zxn` are different targets** (different cfg, defaults, appmake families, and library trees). Do not share recipes between them without reading both pages.

Full classic matrix and changelog notes are **below**. Newlib-only targets are in the next section.

## Newlib platforms (this tree)

These targets define `__Z88DK_NEWLIB` recipes. Prefer the dedicated pages when present:

| Target | Page |
|--------|------|
| `+cpm` | [Platform — CPM](Platform---CPM) — classic default; newlib via **`-clib=new`/`sdcc_*`**; many disc **subtypes** |
| `+rc2014` | [Platform — RC2014](Platform---RC2014) — **`rc2014.cfg`**, default newlib `sdcc_iy` |
| `+yaz180` | [Platform — YAZ180](Platform---YAZ180) — **`yaz180.cfg`** (not `+z180`) |
| `+scz180` | [Platform — SCZ180](Platform---SCZ180) — **`scz180.cfg`** |
| `+hbios` | [Platform — HBIOS](Platform---HBIOS) — **`hbios.cfg`**, RomWBW |
| `+z180` | [Platform — Z180](Platform---Z180) — bare embedded Z180 |
| `+z80` / `+embedded` | [Platform — Z80 embedded](Platform---Z80-Embedded) — **two** cfgs |
| `+zx` | [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) — **`zx.cfg`**, classic default |
| `+zxn` | [ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn) — **`zxn.cfg`**, newlib default (not `+zx`) |
| `+sms` | [Platform — SMS](Platform---SMS) — classic default; newlib optional |

Always confirm flags with:

```text
zcc +<target> -h
```

## Recent target capabilities (changelog v2.3–v2.5)

Cross-check before relying on a claim. Smoke-tested where noted.

| Capability | Platforms / notes | Verified here |
|------------|-------------------|---------------|
| Far heap (classic) | +zx, +sam, +msx (MSXDOS), +aquarius `-clib=aqplus`, +cpm PCW | Pages document; PCW/sam/zx/msx/aqplus checklists |
| New targets | +agon (v2.3), +hector (v2.4), +nabu (v2.3), +zxn classic (v2.1) | agon/hector smoke OK |
| +alphatp2 | v2.5 working | smoke OK (.dsk) |
| +nc `-subtype=ncboot` | v2.4 NC200 boot disc | smoke OK (.img) |
| +sms newlib CLIB | v2.5 | CLIB yes; minimal printf link failed — see SMS page |
| +rc2014 8085 | v2.2+ | smoke OK (acia85) |
| math32/math16 on 8085 | v2.5 | `+cpm -clib=8085 -lm` links `math32_8085`. `--math-mbf32` is the Microsoft option |
| math32 on 8080, gbz80, vm1 | v2.5 | `-lm` links `math32_8080` / `math32_gbz80` / `math32_vm1`. `--math-mbf32` where that product exists |
| math16 on 8080, gbz80 | later | `--math16` with `-clib=8080` / `gbz80`. No `math16_vm1` |
| Migrated CRTs | +hbios, +scz180, +yaz180, +rc2014 under `libsrc/target/` (v2.5) | cfg paths |
| Appmake +hdos | v2.5 | listed in appmake help |
| CP/M disc subtypes | many formats v2.1–v2.4 | `zcc +cpm -h` |
| z80asm local labels (`@name`), Rabbit 5k/6k | v2.4 | [z80asm directives](Tool---z80asm---directives) |
| Classic graphics / gencon refresh | ongoing (2024–2026) | Many targets: shared classic gfx rearrange, gencon modes, font height on MC6847; see target pages |
| +x07 gencon + 4x4 font / faster console | recent | [Canon X-07](Platform---Canon-X07) |
| +z88 gencon + 512×64 mode | recent | [Cambridge Z88](Platform---Cambridge-z88) |
| +alphatp2 lores / gencon | v2.5 | [Alphatronic P2](Platform---Alphatronic-P2) |
| +zxn layer2 / multi-mode graphics | recent | [ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) |
| +trs80 Model II gencon / inverted graphics | recent | [TRS-80](Platform---TRS80) |
| +rc700 graphics build fix | recent | [RC700](Platform-Regnecentralen-RC700) |
| +mc1000 / +phc25 mode + font height | recent | MC-1000, PHC-25 pages |

Truth for the matrix: `doc/features/features.csv` (and target pages). Full release notes: tree `changelog.txt` (incomplete by its own admission).

---

The following table shows the machines supported by the **_classic_** library.

Many features can be tested programmatically using `<features.h>` which is generated from the spreadsheet: [features.csv](https://github.com/z88dk/z88dk/blob/master/doc/features/features.csv)

_Not all columns are visible. Horizontal scroll to see them._

 | Machine | Native Console I/O | [Portable Console](Classic-GenericConsole) | ["Monochrome" Graphics](Classic-Monochrome-Graphics) | [File I/O](stdio) | [Sound](Classic-1-bit-sound) | Other features / notes | 
 |------------|------------|------------|------------|------------|------------|------------|
[ABC80](Platform---Luxor-ABC80) | Yes | 40x24 | 78x72 | No | No | 
[ABC800](Platform---Luxor-ABC800)| Yes | No | No | No | No | Untested |
[Agon Light](Platform---AgonLight) | Yes | Yes | Yes| No | No | |
[MITS Altair 8800](Platform--Altair8800) | Yes | No | No | No | No | |
[Alphatronic P2](Platform---Alphatronic-P2)| No | 80x24 |160x72 lores | No | No | gencon + lores; +cpm subtype |
[Alphatronic PC](Platform---Alphatronic-PC)| No | 40x24 80x24 | 80x72 160x72 | No | No |
[Amstrad CPC](Platform---Amstrad-CPC)| Yes |  Yes | 640x200[+graylib](graylib)| Yes | PSG | CPCRSlib partially imported (no tiles) |
[Amstrad NC100/NC150](Platform---Amstrad-NC) | Yes | Yes | 480x64| No | No | | 
[Amstrad NC200](Platform---Amstrad-NC) | Yes |  Yes | 480x128 | No | No | | 
[Amstrad PCW](Platform---Amstrad-PCW) | Yes |  No | 720x256 | CP/M | No |Extension library to the CP/M base |
[Apple II](Platform---Apple-2) | 40x24 | 40x24 | No | CP/M | No | Extension library to the CP/M base |
[Mattel Aquarius](Platform---Mattel-Aquarius)| Yes | 40x24 | 80x72 | No | 1 bit +PSG | | 
[Bandai RX-78](Platform-Bandai-RX-78) | Yes | 24x23 | 192x184 | No | PSG |
[Bandai Supervision 8000](Platform-Bandai-Supervision-8000) | No | 32x16, 32x12 | 32x16,256x96| No | PSG | |
[Bondwell 12/14](Platform---Bondwell) | Yes | 80x25 | 160x75 | CP/M | 1 bit, 4 bit |Extension library to the CP/M base |
[Bondwell 2](Platform---Bondwell2) | Yes | No | 640x200 | CP/M | No |Extension library to the CP/M base |
[Knight 2000 (Aussie Byte)](Platform---Aussie) | Yes | 80x25| experimental | CP/M | 1 bit| GFX flag set; hires incomplete / experimental | 
[Canon X-07](Platform---Canon-X07) | Yes |  20x4 (30x8 with 4x4 font) | 120x32 | No | No | gencon + hires; font height ioctl | 
[Casio FP-1100](Platform---Casio-FP1000) | No |  40x25,80x25 | 640x200,320x200 | No | No |
[Casio PV-1000](Platform---Casio-PV1000) | No | 28x24 | 56x48 | No | No |
[Casio PV-2000](Platform---Casio-PV2000) | No | 32x24 | 256x192 | No | PSG |
[Cambridge Z88](Platform---Cambridge-Z88)| Yes | Yes (incl. 512x64 graph mode)| 256x64 / 512x64| Yes | 1 bit | Far memory, ZSock, gencon dual text/graph | 
[Camputers Lynx](Platform---Camputers-Lynx)| Yes | 32x32 | 64x64 | No | 1 bit, 4 bit | Support is at an initial stage| 
[Colecovision](Platform--Colecovision)| No | 32x24 | 256x192 | No | PSG |
[Colecovision Adam](Platform--Colecovision-Adam)| No | 32x24 | 256x192 | CP/M only | PSG | CP/M extension
[Commodore 128 (z80)](Platform--Commodore-c128)| No | 40x25 | 80x50, 80x75, 640x200, 640x480 | CP/M only | SID + PSG + 1 bit + 4 bit | [Steve Goldsmith tools](sgtools) are supported | 
[CCE MC-1000](Platform---CCE-MC1000) | Yes | 24..85x24, (hires)/32x16 | 256×192| No | 1 bit | | 
[CP/M](Platform---CPM) | OS calls | ADM-3a / H19 / VT52 + Target specific | Target specific | Yes | No | | 
[Corvette](Platform---Corvette) | CP/M | 64x16 | Not yet | CP/M | No | | 
[DAI](Platform---DAI) | Yes |No | No | No | No | |
[Dick Smith Super-80](Platform---Super80)| No | 32x16 / 80x25 | 64x48 / 160x50 | No | Yes | Both TTL and 6845 video supported 
[EACA EG2000](Platform--EACA-Colour-Genie-EG2000)| 40x24..25| 40x24 - default |  160x96..102 | No | 1 bit +PSG | Sound output via cassette port| 
[Epson PX-4/HC-40](Platform---Epson-PX4)| 40x8 | [30..80x8](Platform---Epson-PX4#the-vtansi-console-driver)| 240x64| No | No | | 
[Epson PX-8/HC-80/HC-88](Platform---Epson-PX8) | 80x8 (80x9*) | 60x10 | 480x64 | No | No | *use the "LCD_7LINES;" macro |  
[Enterprise 64/128](Platform---Enterprise64) | 40x25| No | 336x243*, 672x243*| No | Yes | *GFX via EXOS | 
[Excalibur 64](Platform---Excalibur64) | No | 40x25, 80x25 | No | No | No |
[Galaksija](Platform---Galaksija)| 32x16 (B&W) | 32x16 + 32x26 (Gal+) | 64x48 + 256x208 (Gal+)| No | 1 bit* + PSG (Gal+) | *via tape output | 
[Gemini Galaxy](Platform---Gemini) | Yes | 80x25, 40x25, 32x24 | 160x75 | CP/M | No |Extension library to the CP/M base |
[Genius Leader](Platform-Genius-Leader)| No | 20x2,20x4,30x12 | 240x100 (6000SL)| No | Yes (2000/4000) |
[Hanimex Pencil II](Platform--Hanimex-Pencil-II)| No |32x24 | 256x192 | No | PSG |
[Heath/Zenith HDOS](Platform---HDOS) | 84x24 (TT.SYS) | 80x25 | 80x72(75?), 160x48(50?) | No | No | | 
[Homelab 2](Platform---Homelab2) | No | 40x25 | 80x50 | No | No |
[Homelab 4](Platform---Homelab) | No |  64x32 | 128x64 | No | No |
[Hübler/Evert-MC](Platform--HueblerEvertMC) | 64x24 |  64x24 | 64x24 | No | No |
[Hübler Grafik-MC](Platform--HueblerGrafikMC) | 32x24 | 32x32 | 256x256 | No | No |
[Jupiter Ace](Platform---Jupiter-Ace)| 32x24|  32x24 - default| 64x48, 64x72| No | 1 bit| | 
[Kaypro](Platform---Kaypro) | 80x25 (ADM3) | No | 160x100('84) 80x50('83) | CP/M | No | Extension library to the CP/M base| 
[Kramer-MC](Platform--KramerMC) | 64x16 |64x16 | 64x16 | No | No |
[Krokha (tiny)](Platform--Krokha) | No | 48x32 | 96x64 | No | No |
[Lambda 8300](Platform---Lambda) |  32x24 (TXT)| No | 64x48 |  No | 1 bit* | (via tape output) | 
[LM-80C](Platform--LM80C)| 32x24 | 32x24 | 256x192 | No | PSG |
[Lviv/Lvov PK-01](Platform---Lviv)| Yes |  32x32 | 256x256 | No | No |
[Micro 8085](Platform--Micro8085) | - |  - | - | No | No |
[MicroBee](Platform---Microbee)| Yes |  40x25,64x16,80x24 | 80x50,128x32,160x48 and optional 640x275, 512x256, 320x275, 160x75 | CP/M | 1 bit| Native console: 64x16 when in RUNM mode, 80x24 when used as an extension library to the CP/M base | 
[Mikro 80](Platform--Mikro80) | 64x32 |  64x32 | 128x64 | No | No |
[Micronique Hector](Platform---Hector) | Yes | 28x9 or 30x28 | 112x77 or 240xx226 | No | No |
[Mitsubishi Multi8](Platform---Mitsubishi-Multi8)| Yes |  40x25, 80x25 | 640x200 | No | PSG |
[MSX](Platform---MSX)| 40x24| [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour) |  256x192| No | 1 bit, 4 bit, PSG | GFXLIB by Rafael de Oliveira Jannone| 
[Nabu PC](Platform---Nabu)| 32x24 | 32x24 | 256x192 | No | PSG |
[Nascom](Platform---Nascom)| 48x16 | 48x16 - default| 96x48 | (CP/M) | No | | 
[Grundy Newbrain](Platform---Grundy-Newbrain)| Yes | No | No* | (CP/M) | No | * could work on expanded systems in non-standard mode, via [stream functions](Platform---Grundy-Newbrain#newbrain-specific-functions) | 
[NEC PC-6001](Platform---NEC-PC6001) | 32x16, 32x24| 32x16 | 64x48, 128x192, 256x192 | No | PSG only | | 
[NEC PC-8801](Platform---NEC-PC8801) | 40x25, 80x25 | 40x25, 80x25 | 160x100, 600x200 | No | 1 bit + PSG | Sound supported only on MKII or later models, higher pitch is expected with higher CPU clocks |
[Nichibutsu My Vision](Platform---Nichibutsu-My-Vision) | No |  32x24 | 256x192 | No | PSG |
[Nintendo Gameboy](Platform---Gameboy)| 20x18 | 20x18 | 40x36 | No | No | Uses GBDK library | 
[Northstar Advantage](Platform---Northstar) | 80x24 | No | 640x240 | CP/M | No | Extension library to the CP/M base |
[Osborne 1](Platform---Osborne)| 52x24 |  No | 104x48| CP/M | No | Extension library to the CP/M base (* an official HW mod permitted higher resolutions)| 
[v6z80p (OSCA)](Platform---OSCA) | 40x24| 40x24| 320x200 | Yes | No | 2 different file access libraries | 
[Otrona Attachè](Platform---Otrona) | 80x25 (ADM3) | No |  320x240 | CP/M | No | Extension library to the CP/M base | 
[Memotech MTX](Platform---Memotech-MTX)| 40x24| [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour)| 256x192 | CP/M | PSG | Most of GFXLIB by Rafael de Oliveira Jannone| 
[Pac Man HW](Platform---Pacman)| 28x36| No |  84x72* | No | No lib | * the special font provided in support/pacman must be used| 
[Philips P2000](Platform---Philips-P2000)| 40x24| Monochrome 40x24 |  78×72 | No | 1 bit| | 
[Philips C7420](Platform---Philips-C7420)| 39x20| No |  Not Yet | No | No | | 
[Philips VG-5000](Platform----Philips-VG5000)| 40x24| 40x24| 80×72 | No | 1 bit| | 
[PMD85](Platform---PMD85)| - | 48x32 | 288x256 | No | No | |
[Primo](Platform---Primo)| - | 32x24 | 256x192 | No | 1 bit | |
[Radio-86](Platform--Radio86) | 64x25 | 64x25 | 64x25 | No | No |
[Rabbit Control Module](Platform---Rabbit) || | || |  |
[Regnecentralen RC700](Platform-Regnecentralen-RC700)| 80x25| 80x25 | 160x75| CP/M | No | CP/M base libraries| 
[Robotron Z1013](Platform---Robotron-Z1013)| 32x32| 32x32 - default|  64x64,256x256 | No | No | | 
[Robotron Z9001, KC85/1, KC87](Platform---Robotron-Z9001)| 40x24| 40x24 | 80x48, 320x192| No | 1 bit| Model variants: KC85/1, KC87| 
[(Robotron) VEB Mikroelektronik HC-900, KC85/2..KC85/5](Platform---KC) | 40x32| 40x32 | 320x256 | No | No | Model variants: HC-900 KC85/2..KC85/5 | 
[SAM Coupé](Platform--Sam-Coupe)| 32x24| [24..85x24](Platform---Sinclair-ZX-Spectrum#the-vtansi-console-driver) (Colour) |  256x192 512x192  | No | PSG (SA1099 eTracker)+1 bit| Sprite Pack. Music might play at a higher pitch due to CPU frequency. | 
[Samsung SPC-1000](Platform-Samsung-SPC-1000)| 32x16 | 32x16 + 32x24 | 64x32 + 256x192 | No | Yes | VDP extension is supported
[Sanyo MBC-200/1200](Platform---Sanyo) | 80x33 | 80x33, 80x40 | 640x400 | CP/M | 1 bit | Extension library to the CP/M base |
[Sanyo PHC-25](Platform---Sanyo-PHC-25)| 32x16, 32x24| 32x16 | 64x48, 128x192, 256x192 | No | PSG only | | 
[Sega Master System](Platform---SMS) / (Game Gear) | 32x24 (20x16) | 32x24| 256x192 || PSG (+ 1 bit) | |
[Sega SC-3000/Sega SG-1000](Platform---Sega-SC3000) | 40x24 | [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour) |  256x192 | No | PSG (+ 1 bit)  | Most of GFXLIB by Rafael de Oliveira Jannone | 
[Sharp PC-G8xx, PC-E2xx](Platform---Sharp-PC)| No | 24x4 *(24x6 / 36x8 / 36x5)| 120x28, 144x32, 144x48 | No | 1 bit** | *(-clib=g850b / -clib=g850 / -clib=g815) **HW required |
[Sharp MZ (80,700,800,1500)](Platform---Sharp-MZ) | 40x25| 40x25| 80x50 | No | PSG | Many appmake extras | 
[Sharp OZ](Platform---Sharp-OZ700) | Yes | No  | 239x80| No | No | Experimental| 
[Sharp MZ2500](Platform---Sharp-MZ2500) | 40(80)x25 | 40x24, 80x24 | No | No | No  | Initial support, max 24kb | 
[Sharp X1](Platform---Sharp-X1)| No | 40(80)x25|  320(640)x200  | No | PSG only | | 
[S1MP3](Platform---S1MP3)| No | Yes | No | No | No | | 
[Sinclair ZX80](Platform---Sinclair-ZX80) | 32x24| 32x24 (TXT)| 32x24 - default| 64x48[+graylib](graylib) | as for ZX81| Good compatibility with ZX81, tricks to try keeping the display stable| 
[Sinclair ZX81](Platform---Sinclair-ZX81) | 32x24| 32x24 (TXT), [24..85x24](Platform---Sinclair-ZX81#the-vtansi-console-driver) (HRG), 42x32 (WRXI) | 64x48, 64x72 (UDG), +HRG, 256x384 (WRXI)| No | PSG only | |
[Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) | [32x24 and 64x24](Platform---Sinclair-ZX-Spectrum#the-standard-zx-spectrum-console-driver) | [24..85x24](Platform---Sinclair-ZX-Spectrum#the-vtansi-console-driver) (Colour) | 256x192 | Yes | 1 bit + PSG| Sprite Pack. Native file IO available for +3 and Microdrive; BASIC driver supports many other disc types. | 
[Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) | [32x24,64x24] | [24..85x24](Platform---Sinclair-ZX-Spectrum#the-vtansi-console-driver) (Colour) | 256x192 ULA + Timex hires + **Layer2** | Yes | 1 bit + PSG| Multi-mode gencon/graphics; see page | 
[Exidy Sorcerer](Platform---Sorcerer)| 64x30| 64x30 | 128x60| No | No | '--300bps' extra mode in appmake| 
[Sol20](Platform---Sol20)| No | 64x16 | 64x16 | No | No | | 
[Sony SMC-70/SMC-777](Platform---SMC-777)| 80x24| 40x25 + 80x25 | 80x50, 160x50, 320x200, 640x200 | CP/M | PSG | Extension library to CP/M.|
[SORD M5](Platform---Sord-M5)| 32x24| [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour)| 256x192 | No | PSG (+ 1 bit) | Most of GFXLIB by Rafael de Oliveira Jannone | 
[S-OS (The Sentinel)](Platform---SOS)| OS calls | No  | No |  Yes | No | Multi platform OS published in a Japanese PC magazine | 
[Специалист/Specialist](Platform--Special)| 48x32  | 48x32 | 384x256 | No | No |  |
[Spectravideo SVI](Platform---Spectravideo)| 40x24| [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour),  80x24 (SV-806)| 256x192 | No | 1 bit, 4 bit, PSG | GFXLIB by Rafael de Oliveira Jannone| 
[Sprinter](Platform---Peters-Plus-Sprinter)| 80x35 | 80x35 (Colour)| 80x35 -default | Yes | No | Experimental port. Developed under the SPRINT emulator| 
[Tatung Einstein](Platform---Tatung-Einstein)| 40x24| [24..85x24](Platform---MSX#the-vtansi-console-driver) (Colour), 80x25 (TK-02)  | 256x192 | Yes | No | Extension library to CP/M.Most of GFXLIB by Rafael de Oliveira Jannone|
[Tesla Ondra](Platform--Ondra-Vili) | 40x32 | 40x32 | 320x256 | No | No | |[TI82](Platform---TI-Calculators)| 16x8 | 32x8 (B&W) | No | 
[TI82](Platform---TI-Calculators)| 16x8 | 32x8 (B&W) | 96x64[+graylib](graylib)| No | 1 bit| Grey graphics run on the VTI emulator but problems have been reported with the real hardware| 
[TI83](Platform---TI-Calculators)| 16x8 | 32x8 (B&W)  | 96x64[+graylib](graylib)| No | 1 bit| Sound output via infrared port| 
[TI83+](Platform---TI-Calculators)| 16x8 | 32x8 (B&W)  | 128x64 [+graylib](graylib)| No | 1 bit| Sound output via infrared port|
[TI85](Platform---TI-Calculators)| 21x8 | 32x8 (B&W)  | 128x64| No | 1 bit| Sound output via infrared port| 
[TI86](Platform---TI-Calculators)| 21x8 | 32x8 (B&W)  | 128x64| No | 1 bit| Sound output via infrared port| 
[TIM-011](Platform---TIM011) | 80x24| 64x32 | 512x256 | CP/M | No  | CP/M base libraries| 
[TIKI-100](Platform---Tiki100) | Yes | 128x32,64x32,32x32 | 1024x256 | CP/M | 4 bit, PSG | Extension library to the CP/M base| 
[Toshiba Pasopia 7](Platform---Toshiba-Pasopia7) | No | 40x25 | 80x25 | No | No | |
[TRS-80](Platform---TRS80) | 64x16 (80x72) | 64x16 - default (+ Model II 80x72 gencon)| 128x48 384x192 512x192 640x240 | No | 1 bit| Cassette 1-bit; Model II business/inverted gencon; optional HR boards |
[TRS80 M100, & Kyotronic compatibles](Platform---M100) | 40x8  | Yes (gencon) |  240x64 | No | No | Hires plot; limited point/xor | 
[TS2068](Platform---Timex-TS2068)| [32x24, 64x24, 128x24](Platform---Sinclair-ZX-Spectrum#the-standard-zx-spectrum-console-driver) | [24..85x24](Platform---Sinclair-ZX-Spectrum#the-vtansi-console-driver) (Colour) | 256x192 512x192 | No | 1 bit| Sprite Pack | 
[Вектор-06Ц/Vector06c](Platform-Vector06c)| No  | 32x32 | 256x256 | No | PSG |  |
[Visual 1050](Platform---Visual-1050) | 80x25 | 80x25 | 640x300 160x75 | CP/M | No | Extension library to the CP/M base |
[Videoton TV Computer](Platform--TVC)| 16x24, 32x24 - default, 64x24 | No  | No | No | No | graphics.h partially supported |
[VTech Laser 350/500/700](Platform--Laser-350-500-700) | 40x24  | 40x24 and 80x24 | 80x48,160x48,320x192 | No | 1 bit | |
[VZ/Laser 200](Platform---VZ200) | 32x16| 32x12 (B&W)| 128x64 + 64x32| No | 1 bit| | 
[Xerox 820 / Ferguson BigBoard](Platform---Xerox-820) | 80x24| 80x24 | 80x24| CP/M | 1bit (820ii only) | CP/M base libraries| 
[Xircom Rex 6000](Platform---Xircom-REX6000) | No  | No | No | No | No | Graham Cobb's stdio library was due to be integrated into z88dk v1.6. The Rex supplies has its own library mostly divergent from the standard z88dk library | 
[Z80 TV Game](Platform--Z80TVGame) | No  | 21x26 | 168x208 | no | 1bit | |
ZXVGS| -| No | - | Yes | -| Not entirely integrated since we're not sure how to classify it!| 

