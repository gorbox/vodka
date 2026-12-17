# Running VODKA on Linux through Steam (this fork's setup)

This documents how this fork is actually run on the author's Linux gaming box and
how to launch it the same way through Steam. It is specific to this machine
(RTX 4070 SUPER, 12 GB, Arch/CachyOS, GE-Proton) but the mechanics transfer to any
Linux box with an NVIDIA GPU and a Steam install.

## How it runs on Linux

VODKA ships a Windows x64 executable (`vodka.exe`). On Linux there is no native
rebuild for the game runtime — the Windows PE runs under **Proton** (Wine +
DXVK + vkd3d-proton). Direct3D 12 calls in `vodka.exe` are translated to Vulkan by
**vkd3d-proton**, so the GPU driver (NVIDIA, Vulkan) does the real work.

The whole launch is wrapped in a single shell script,
`~/.local/bin/vodka.sh`, which:

1. Points Proton at the standalone install: `/mnt/ssd2/gtavi/vodka-win64/`.
2. Points the game at the Series build: `/mnt/ssd2/gtavi/GTA6.Xbox.v1.0.2.1/`.
3. Exports every `LARP_*` path as a **Windows `Z:\...` path** (Proton maps `/`
   to `Z:`), because `vodka.exe` is a Windows program and only understands
   Windows paths.
4. Runs the README "Command line" quick start under Proton:
   `vodka.exe run <game>\game_scarlett_master.exe --execute --console series-s`.

Key locations on this box:

```
VODKA install   /mnt/ssd2/gtavi/vodka-win64/        (vodka.exe, dlss/, fsr/, mfg/, streamline/, D3D12/, data/, cache/, logs/)
Game files      /mnt/ssd2/gtavi/GTA6.Xbox.v1.0.2.1/ (game_scarlett_master.exe, darner.exe, ...)
Proton          ~/.local/share/Steam/compatibilitytools.d/GE-Proton11-17-x86_64/proton
Steam prefix    ~/.local/share/Steam/steamapps/compatdata/2624481497
Wrapper         ~/.local/bin/vodka.sh
Per-fork saves  <install>/vodka-win64/data/<profile>/settings.ini  (e.g. data/7952987A/settings.ini)
Game log        <install>/vodka-win64/logs/play.log
```

### The wrapper (`~/.local/bin/vodka.sh`)

The essential parts, annotated:

```bash
VODKA_DIR="/mnt/ssd2/gtavi/vodka-win64"
GAME_DIR="/mnt/ssd2/gtavi/GTA6.Xbox.v1.0.2.1"
WIN_GAME_EXE='Z:\mnt\ssd2\gtavi\GTA6.Xbox.v1.0.2.1\game_scarlett_master.exe'

PROTON="$HOME/.local/share/Steam/compatibilitytools.d/GE-Proton11-17-x86_64/proton"
APP_ID="2624481497"

# Windows paths, matching the README quick start
export LARP_DATA_DIR='Z:\mnt\ssd2\gtavi\vodka-win64\data'
export LARP_CACHE_DIR='Z:\mnt\ssd2\gtavi\vodka-win64\cache'
export LARP_DLSS_PATH='Z:\mnt\ssd2\gtavi\vodka-win64\dlss'
export LARP_STREAMLINE_DIR='Z:\mnt\ssd2\gtavi\vodka-win64\streamline'
export LARP_MFG_UNLOCKER='Z:\mnt\ssd2\gtavi\vodka-win64\mfg\MFGUnlocker.dll'
export LARP_FSR_PATH='Z:\mnt\ssd2\gtavi\vodka-win64\fsr'

export LARP_RESOLUTION="${RESOLUTION:-1600x900}"
export LARP_FRAME_RATE="${FRAME_RATE:-60}"
export LARP_SHADER_OPT=0
export LARP_TITLE_WATCHDOG=lock-retry
export LARP_FRAME_GENERATION=2x
export LARP_UPSCALER_SCALE=performance
export LARP_TEXTURE_DETAIL="2 levels down"
export LARP_KEPT_MIPS_MB=128
```

### The two fixes this fork carries (why the env is set this way)

- **Xid 109 / "device removed (0x887A0004/0005)" crash after 10–40 min.**
  The NVIDIA driver's per-app shader heap is too small for `vodka.exe`. The fix is
  the exact DRS bit VODKA's own `nvprofile` writes (`0x001ABC0F` bit `0x40000000`),
  applied through dxvk-nvapi:

  ```bash
  export DXVK_NVAPI_DRS_SETTINGS=0x1ABC0F=0x40000000
  export DXVK_NVAPI_LOG_LEVEL=info
  export PROTON_ENABLE_NVAPI=1
  ```

- **VRAM budget.** On Linux the NVIDIA driver reports the full 12 GB physical VRAM
  as VODKA's budget, so streaming pressure only engages near 12 GB — but the
  compositor, Steam and the frame-gen layer already hold ~2.5 GB, so VRAM exhausts
  and the driver pages (freeze) before VODKA thins its pools. Capping the budget
  makes streaming pressure engage early:

  ```
  --card-budget 6144 --stream-budget 2000
  ```

  **6144 is the verified-stable value** (VRAM plateaus ~9.4 GB). Do **not** drop to
  4096: a too-low budget makes the streaming pool thrash (constant evict/reload),
  which balloons transient vkd3d-proton allocations and re-trips the freeze.

The final argument vector:

```bash
vodka.exe run 'Z:\mnt\ssd2\gtavi\GTA6.Xbox.v1.0.2.1\game_scarlett_master.exe' \
  --execute --console series-s --card-budget 6144 --stream-budget 2000
```

Pass `series-x` as the first arg to `vodka.sh` to switch to the Series X profile.

## Launching it "my way" through Steam

The wrapper is registered as a **non-Steam game** in Steam, so launching is a
normal Steam "Play" — but there is one hard rule:

> **Launch ONLY from the Steam GUI Play button.**
> Do **not** use `steam steam://rungameid/2624481497` from a terminal — that
> crashes Steam (`steamid.cpp (696) Unknown GameID type`). The GUI Play button
> runs the exact same `vodka.exe` through GE-Proton and does not have this bug.

### The Steam shortcuts

In `shortcuts.vdf` (`~/.local/share/Steam/userdata/*/config/shortcuts.vdf`) there
are two VODKA entries plus the larp/VIctory fork entry:

| Steam name        | Target (Exe)                       | Notes |
|-------------------|------------------------------------|-------|
| `GTA VI (VODKA)`  | `/home/gorbox/.local/bin/vodka.sh` | Empty Launch Options; defaults to **series-s** |
| `vodka-steam.sh`  | `/home/gorbox/.local/bin/vodka-steam.sh` | Forwards to `vodka.sh`; default **series-s** |
| `GTA VI (VIctory)`| `/home/gorbox/.local/bin/larp-steam.sh`   | The **other** larp/VIctory fork — separate data dir, not VODKA |

`vodka-steam.sh` is just a forwarder so the Steam Input controller template
attaches to the right appid:

```bash
#!/usr/bin/env bash
exec /home/gorbox/.local/bin/vodka.sh "${1:-series-s}"
```

To override the profile, put `series-x` in that shortcut's Steam **Launch Options**.

### Why Steam vs direct launch makes no difference to settings

Frame generation, upscaling, texture detail and the kept-mips cap are read from
the fork's own `data/<profile>/settings.ini` (here `data/7952987A/settings.ini`),
**not** from the launcher. The wrapper sets only resolution / frame rate / shader
opt plus the paths — so a Steam launch and a direct `vodka.sh` launch end at the
same `settings.ini` and behave identically. Steam is purely the convenient,
always-consistent entry point (and it preserves the Xid-109 shader-heap pin and
the `--card-budget 6144` cap, since those live in `vodka.sh`, not in Steam).

### Fresh-launch checklist (in order)

1. Open Steam, right-click the VODKA shortcut → **Properties**, confirm the target
   is `/home/gorbox/.local/bin/vodka.sh` and Launch Options are empty (or
   `series-x` if you want Series X).
2. Click **Play** (the green button). Wait — first Proton invocation initializes
   the prefix, which can take a while.
3. Watch `tail -f /mnt/ssd2/gtavi/vodka-win64/logs/play.log` for the launch line and
   any shader-compile skips.
4. If it crashes with a device-removed error, check `DXVK_NVAPI_DRS_SETTINGS` and
   `PROTON_ENABLE_NVAPI` are still exported (see the Xid-109 fix above).
5. If it freezes after 10–40 min, confirm `--card-budget 6144` (not 4096) is still
   in the wrapper's argument vector.

## Rollback (single-file swap)

`vodka.exe` carries **only** code. Everything else — `vodka.sh`, settings, the
DXC/DLSS/FSR/MFG/Streamline DLLs, `lsfg-vk` config, `cache/`, `logs/` — survives a
single-file exe swap. Backups are named `vodka.exe.bak-YYYYMMDD-HHMMSS` and
`vodka.exe.stock-vX.Y.Z` in the install dir. To revert:

```bash
cd /mnt/ssd2/gtavi/vodka-win64
cp -p vodka.exe vodka.exe.bak-$(date +%Y%m%d-%H%M%S)   # snapshot current first
cp -p vodka.exe.bak-<TIMESTAMP> vodka.exe              # restore target
sha256sum vodka.exe                                     # verify
```

Only wipe `cache/shaders` and `cache/pipelines` if `shader-replace/` differs
between the old and new builds (`diff -rq`).
