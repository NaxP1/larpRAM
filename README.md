# LarpRAM

**LarpRAM** is a modified build of **larp – GIMZZY build 2.0**, with the RAM and stutter fixes of
**cnf-extras** (7 Dec 2026) merged in. larp itself is a modified version of
[VIctory](https://github.com/Marvisak/VIctory), a compatibility layer that runs an Xbox Series title
natively on Windows from files the user supplies.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is
not affiliated with or endorsed by the game's developer or publisher, Microsoft, NVIDIA, AMD or Intel.

This is a modified version of GIMZZY's build (see `COPYRIGHT-GIMZZY.txt`), as its license term asks to say.

## What LarpRAM changes

On top of GIMZZY 2.0, the cnf-extras patch (`changes.patch` against larp 67a25de) is merged. On by
default for `larp run` (`apps/larp/src/defaults.rs`; `LARP_DEFAULTS=off` turns them all off, and any
single switch can be set to `0`):

| Switch | What it does |
|---|---|
| `VIEW_SHAPES` | Names views of per-frame memory by a ring slot instead of a shape kept for the whole run: fixes the view-shape table filling up after a few minutes and the memory growth that follows. |
| `HEAP_AHEAD` | Upload and card heaps made ahead on a worker, not on demand in play. |
| `BUFFER_AHEAD` | Card copies of small title buffers made on a worker when their view is written. |
| `COPY_SLABS=verify`, `ONE_MAKER` | Small host copies cut from standing heaps; one thread makes a given copy. |
| `VIEW_FINISH_GUARD`, `RECSET_GUARD`, `CARD_WAIT`, `HOOK_CATCH`, `FEED_ON_STALL` | Stability guards. |
| `RECORD_SIDE` | Priority and core placement for the recording threads. |
| `STALL_STACKS=report` | Thread stacks in the log when a frame runs long (report only). |

Where GIMZZY 2.0 and cnf-extras carried the same fix, GIMZZY's version is kept and the cnf-extras one is
not wired in: audio lead/priority, console instruction patches, heap-table cache, view mirror, release of
held parts, list reuse, readback landing, BC7 dictionary fix, save recovery, driver shader-cache trim,
present planes. The reasons are written above `DEFAULTS` in `apps/larp/src/defaults.rs`.

Measured on one PC (RTX 5070 Ti Laptop, 32 GB, Intel hybrid CPU), Gimzzy 2.0 vs LarpRAM, same area:
private memory after loading about 27.7 GB → 21–23 GB, free RAM about 1 GB → 2.5–8 GB. Your numbers will
differ.

**Tip (Intel hybrid / Core Ultra CPUs):** if the game freezes for a second or more in busy places, set
`recording_threads = 5` in `options.ini` (`LARP_SUBRENDER_WORKERS=5`). On the PC above this took the
freezes from about 10 in 25 min to none in 56 min.

## Not included

- No game files. The replacement shaders (`shaders/replace/`) are translations of the title's own
  programs and are not in this repository: point `LARP_SHADERS_DIR` at a local copy (the folder that
  holds `replace\`) before building, or the build goes on without them.
- No third-party mods (MFG Unlocker, Menyoo, VI-Ultrawide) and no NVIDIA/AMD/Microsoft binaries.

## Building

Requirements: Windows 10/11 x64, Rust (pinned in `rust-toolchain.toml`), Visual Studio Build Tools with
the C++ workload, and `dxc` (the one `DXC` names, else the newest of the Windows Kits, else `dxc` on the
path).

```powershell
$env:LARP_SHADERS_DIR = 'D:\path\to\shaders'   # optional, see above
cargo build --release -p larp
target\release\larp.exe run <game dir>\<the title's exe> --execute
```

## Credits

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its contributors is the base of
  everything here. GPL-3.0-or-later; so is this fork.
- **larp** and **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)** by their authors and
  contributors (see `CREDITS-HOMIE.txt`).
- **GIMZZY** for the GIMZZY build 2.0 (`COPYRIGHT-GIMZZY.txt`, `CHANGES.txt`, `CREDITS.txt`).
- **cnf-extras** by its authors (7 Dec 2026 public package) for the RAM and stutter additions.
- **[XCL](https://github.com/ivall/xcl)** by ivall and its contributors (GPL-2.0-only), used as a
  reference; fixes inspired by it were written anew.
- **[Darner](https://git.gtahub.st/TrustNo1/Darner)** by TrustNo1 and its contributors (GPL-3.0): mouse
  and keyboard support, Streamline frame generation.
- **[DelusionFix](https://github.com/DelusionalWizard/DelusionFix)** (GPL-3.0-or-later).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE). This program is distributed WITHOUT ANY WARRANTY.
