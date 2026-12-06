# larp-amd-linux

A fork of [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) for **AMD Radeon GPUs on Linux** (Proton / Wine). It combines upstream's Linux and AMD branches and adds AMD fixes that upstream has not merged yet, including a fix for torn mouths that works on the **stock Mesa (RADV) driver**.

larp is a modified version of [VIctory](https://github.com/Marvisak/VIctory), a compatibility layer that runs an Xbox Series title from files the user supplies.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

---

## What this branch is

The `amd-linux` branch is:

1. **Upstream `linux-test`** (larp v1.1.10 with the Linux / Proton scripts)
2. **+ upstream `amd-test`** (the AMD Radeon branch, v1.1.8-amd), merged
3. **+ one commit of extra fixes** (below)

### Extra fixes in this fork

| Fix | Switch | Source |
|---|---|---|
| **Torn / distorted mouths fixed on stock RADV.** Compute programs that pass data between threads across group barriers get globally coherent buffer views, so a read after the barrier no longer finds stale data in the other compute unit's cache. No patched Mesa needed. | `LARP_COHERENT_VIEWS=0` turns it off | [blueoutpost/CNF-Larp-linux-amd](https://git.gtahub.st/blueoutpost/CNF-Larp-linux-amd) |
| **Wave32 retry:** a shader that does not translate for AMD's 64-lane waves is translated again in the 32-lane form tested on NVIDIA (faces, water) | — | [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) |
| **`WaveSize(32)`** on four replacement shaders, for the same reason | — | [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) |
| **Heap indices read once per wave** on AMD cards, against device-lost crashes on RX 6000 / 7000 / 9000 | `LARP_HEAP_FIRST_LANE=0\|1` | [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) |
| **RDNA 2 detection** (RX 6000 under Windows) | — | [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) |
| **Audio switches** against crackling and clipping from in-world speakers, TVs and phone calls | `LARP_DSP_GAIN` (0–4), `LARP_DSP_CONVOLVE=0` | [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd), idea from the Gimzzy build |

Tested on an RX 9070 XT (RDNA 4) on Arch-based Linux. Other RDNA cards are being tested.

---

## Quick start (Arch-based Linux, AMD GPU)

**1. Packages**
```bash
sudo pacman -S --needed base-devel git rustup clang lld llvm directx-shader-compiler umu-launcher winetricks
rustup default stable
cargo install cargo-xwin
```

**2. GE-Proton 11-16** — download `GE-Proton11-16-x86_64.tar.gz` from [GE-Proton releases](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton11-16) and extract it into `~/.steam/steam/compatibilitytools.d/`.

**3. Build**
```bash
git clone -b amd-linux https://github.com/MrStuffnStuff/larp-amd-linux larp
cd larp
./linux/build.sh --install-toolchain
```

**4. FSR DLLs** (FidelityFX SDK v2.4.0; all three must come from the same release)
```bash
cd /tmp
git clone --depth 1 --branch v2.4.0 --filter=blob:none --no-checkout https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK.git ffx-sdk
cd ffx-sdk
D=Kits/FidelityFX/signedbin
git checkout HEAD -- $D/amd_fidelityfx_loader_dx12.dll $D/amd_fidelityfx_upscaler_dx12.dll $D/amd_fidelityfx_framegeneration_dx12.dll
mkdir -p ~/.config/larp/fsr && cp $D/*.dll ~/.config/larp/fsr/
cd /tmp && rm -rf ffx-sdk
```

**5. `~/.config/larp/linux.env`** — set your game path first.
```bash
LARP_GAME_EXE='/path/to/game/game_scarlett_master.exe'
LARP_HOME="$HOME/.local/share/larp"
PROTONPATH="$HOME/.steam/steam/compatibilitytools.d/GE-Proton11-16-x86_64"
LARP_LINUX_GPU=amd
LARP_FSR_PATH='Z:\home\<you>\.config\larp\fsr'
LARP_UPSCALER=fsr
LARP_UPSCALER_SCALE=balanced
LARP_PROMPTS=xbox
LARP_WINE_NO_SPARSE=0
```
- `LARP_FSR_PATH` must be a Windows-style `Z:\` path.
- `LARP_WINE_NO_SPARSE=0` frees several GB of VRAM on AMD. **Remove it on NVIDIA**, where the default works around a driver crash.

**6. Run**
```bash
./linux/setup.sh
./linux/run.sh
```
Wait for the pipeline counter to reach 100% — input is held until then. For the Series S profile: `./linux/run.sh -- --console series-s`, or switch it in the F10 menu.

**Updating:** `git pull`, rebuild, and delete `~/.local/share/larp/cache`. Back up `~/.local/share/larp/data/7952987A/` first.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Torn mouths | Make sure you built this branch and deleted the cache; check `LARP_COHERENT_VIEWS` is not `0` |
| View heap / descriptor heap errors | Use GE-Proton 11-16 or newer |
| FSR shows `none` | All three DLLs from SDK v2.4.0; `Z:\` path in `LARP_FSR_PATH` |
| VRAM full | `LARP_WINE_NO_SPARSE=0` |
| Black world, HUD works | Rerun `./linux/setup.sh` (installs Microsoft's `d3dcompiler_47.dll`) |
| `Exec format error` from Proton | You installed the aarch64 GE-Proton; use x86_64 |
| GPU hang (`ring gfx timeout` in `dmesg`) | Test at stock GPU clocks; report with `play.log` and the amdgpu devcoredump |

Upstream's full docs are in [`docs/`](docs/) (Linux: [`docs/linux.md`](docs/linux.md); all switches: [`docs/environment-variables.md`](docs/environment-variables.md)).

---

## Credits & License

This fork only combines and ports other people's work:

- **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)** and its contributors — the base, the `linux-test` and `amd-test` branches (GPL-3.0-or-later). See upstream's README for its full contributor list.
- **[iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd)** — AMD fixes (GPL-3.0-or-later).
- **[blueoutpost/CNF-Larp-linux-amd](https://git.gtahub.st/blueoutpost/CNF-Larp-linux-amd)** — coherent-views mouth fix (GPL-3.0-or-later).
- **[LloydNicholson/VIctory-Linux](https://github.com/LloydNicholson/VIctory-Linux)** — the earlier patched-RADV (CU mode) mouth workaround this fork's fix replaces, and the diagnosis behind it.
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors — the original layer (GPL-3.0-or-later).
- **[Darner](https://github.com/tyr0nsur/Darner)** and **[XCL](https://github.com/ivall/xcl)** — credited upstream.

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
