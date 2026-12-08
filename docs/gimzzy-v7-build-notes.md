# GIMZZY V4 / v7 build notes and measurements

These notes record a community build that is **not** LarpCity `main`: the
GIMZZY V4 shader work plus the local `v7-mega-all` branch, assembled on
2026-12-07. They are here because the measurements, the shader-set layout and
the packaging rules are useful to anyone maintaining a LarpCity fork, even
though the build itself is a separate lineage.

The build is GPLv3 software. It contains no game files, saves, caches or logs.

## Build identity

| Item | Value |
|---|---|
| Branch | `v7-mega-all` |
| Commit | `e22bf872a875423be2b040dcd4d7b171f8fce5a8` (2026-12-07 21:53 -0500) |
| Base | GIMZZY V4 (2026-12-05) on the larp/CNF/larp-dilih line |
| Program | `bin\larp.exe`, 20,993,024 bytes |
| SHA-256 | `1E6F31FD8EE374B0C8206481B9963F1528D3365B8552B6C2810520EF1D7629A2` |
| Test GPU | RTX 4080, 2560x1440, 60 fps cap |

The branch is a separate root from LarpCity `main`. Do not merge it into
`main`; keep it as a build branch and cherry-pick only changes that fit the
main tree.

## What the build changed

- GIMZZY V4 shader translator: tiled shadows stripped, counted loops,
  `USER_ZERO`, split joins, `R32_UINT` classifiers and the skip-procedural ray
  flag.
- Whole-wave rules for the deferred lighting pass, the 64-lane local shadow
  trace and the RT local-shadow tile classification.
- `CS_ShadowRenderTiledMiscCB` as lane pairs on 32-lane hosts.
- DLSS Ray Reconstruction (gbuffer + rrdecode + dlss-rr) alongside DLSS 5.
- DLSS 5 Neural Rendering (DLSS-NR, NGX feature 18).
- GIMZZY V4 speckle filter and dynamic weather/season fix.
- Startup-settle reset for DLSS 5 + Streamline DLSS-G, faster 1x->2x
  recovery, and history resets on resize, Alt-Tab gaps, guide transitions and
  NR toggles.
- DLSS-G stale-history reset and abandoned-input rejection.
- AVX2 BCPack decode, FTZ/DAZ denormal flushing, audio/XMA fixes, wave32 +
  sampler + water + quad-mask visual fixes.
- Screen-effect options: depth of field, vignette, aim vignette, dark edges.
- 262,144-entry host-copy streaming change so world streaming no longer falls
  back to a whole-heap pass.
- Settings.ini hardening and the v7 startup resets.

## Settings used in the recorded run

The 60-second clip was captured with:

```ini
upscaler = dlss-rr
frame_generation = 2x
dlss_nr = on
speckle_filter = on
lod_scale = 1.5
small_cull_threshold = default
vignette = off
aim_vignette = off
dark_edges = off
```

Output was 2560x1440 at a 60 fps cap. These are the settings to compare
against when checking a change; a different upscaler or LOD scale is a
different measurement.

## Shader set: 155 + 21 + interface

The active GIMZZY set is **156 files**:

- the 155 stock shaders, plus
- 21 GIMZZY V4 replacements (`*.dxil`), plus
- `926c46bab3b86bd6.compute.interface`.

The set is all-or-nothing. A mixture of stock and GIMZZY replacements can
render incorrectly or crash, and a count-only check will pass a mixed folder.
Verify each active file against the canonical stock and GIMZZY sets:

1. Every stock file is present.
2. A file with a GIMZZY replacement hashes to either the stock or the GIMZZY
   copy.
3. The GIMZZY replacements are either all applied (and the interface is
   present) or none are.
4. No extra files are present.

The package keeps both sets under `bin\shader-sets\stock` and
`bin\shader-sets\gimzzy`, and copies the selected set into
`bin\shader-replace`. Close the game before switching. The stock set is the
fallback for A/B tests.

## Frame-time measurements

Measured on the RTX 4080 at 2560x1440, 60 fps cap, from 60-second captures.
The figure is the share of frames slower than 45 ms:

| Configuration | Frames > 45 ms |
|---|---|
| Pre-GIMZZY | 2.8-3.0% |
| GIMZZY + DLSS SR | 8.2% |
| GIMZZY + DLSS RR | 22.3% |
| Praised RR run | 17.4% (n=69, median 39.7 ms, p90 46.1 ms) |

Ray Reconstruction is heavier than DLSS SR. The praised run still used RR for
image quality, but 17.4% over 45 ms is not a smooth 60 fps. If a change makes
RR stutter more, test DLSS SR or a lower DLSS mode before blaming the shader
set. Judge performance on the second run: the first launch after a build or
shader change rebuilds caches and is slower.

## Weather fix

The dynamic weather/season fix is enabled with:

```text
LARP_WEATHER_FIX=1
```

It installs 11 hooks (11/11 in the praised run). The fix targets weather and
season transitions that otherwise stall or glitch. It is independent of the
upscaler, but it is part of the build identity: a run without it is not the
same measurement.

## Startup settle and history resets

DLSS 5 and Streamline DLSS-G hold history from the previous session. The
build resets it automatically after startup settles, after a resize or an
Alt-Tab gap, after guide transitions, and when NR is toggled. DLSS-G also
gets a faster 1x->2x recovery and rejects abandoned inputs. This removed the
"first seconds look wrong" and "frame generation stays at 1x" cases without
asking the player to toggle the setting twice.

## Packaging rules that survived testing

- Put a `MANIFEST.sha256` over every **immutable** file and verify it before
  installing. Do not include the active shader folder or user-editable
  `options.ini` / `bindings.ini`; check those separately, or a legitimate
  settings change makes verification fail.
- `install.ps1 -Verify` should be hash-only and exit 0/1. A separate
  `-GameDir` path writes `game_dir`, validates `game_scarlett_master.exe` and
  applies the shader set without starting the game.
- Keep `play.cmd`, `configure.cmd`, `shaders-gimzzy.cmd` and
  `shaders-stock.cmd` as thin wrappers. An agent can drive the `.ps1` files
  directly.
- Ship no `data\`, `cache\`, `logs\`, saves, old executables or launch
  backups. The package is a program, not a user profile.
- Roll back a build by copying the current `bin\larp.exe` to
  `bin\larp.<date>-prev.exe`, then replacing it with the previous build and
  restoring `data\` if the settings changed. Document this; do not ship the
  old executables in the package.
- One game instance at a time. Two copies share the GPU and the shader cache
  and produce meaningless measurements.

## Controller note: leave SDL3 out for DualSense

The build keeps `SDL3.dll` out of `bin\`. Xbox pads work without it, and the
native DualSense HID path is used when SDL3 is absent. Add SDL3 only when a
controller needs SDL's mappings (Switch Pro, 8BitDo, generic pads); do not add
it just because a DualSense is connected.

## MFG Unlocker attribution

`bin\mfg\MFGUnlocker.dll` is dashdogy's MFG Unlocker (MIT for its own code).
It also carries Intel XeSS Frame Generation program data under Intel's terms.
Ship its `LICENSE` and `NOTICE.md` beside the DLL and credit it in
`CREDITS.txt` / `THIRD-PARTY-NOTICES.txt`. The DLL in this build is
byte-identical to the GIMZZY V4 package copy (SHA-256
`AE31D1D40AD47C017E7A61C94B40EE828475EBC544BF4A84711C70B7FA46DB7C`).

## Thanos-Larp V5.5.2: what is worth taking

`LovelyCrybaby/thanos-larp` is a different fork (Foolery Larp), not a drop-in
patch for LarpCity. Its V5.5.2 source zip is 485 files / 53.8 MB. Useful
ideas, not code to copy:

- The AMD shader workarounds for RX 7000 / RX 9000 are on by default there;
  current LarpCity already has its own AMD crash fix, so do not re-port this.
- A **Check for Updates** button, an **Open Logs Folder** button, and the
  installed version in the launcher status bar are good launcher UX.
- It rebuilt translated shaders once on the first start after the AMD fix and
  told the player to press **Precompile Pipelines** again. Say this in release
  notes whenever a change touches shaders.

## What not to repeat

- Do not mix shader sets or verify them by file count alone.
- Do not put mutable config files in the hash manifest.
- Do not unlock add-ons unconditionally; default `licenses = none` and let
  the player choose what they own.
- Do not ship `SDL3.dll` for DualSense and then wonder why the HID path is
  gone.
- Do not judge a build on its first launch after a shader or exe change.
- Do not run two instances, and do not benchmark with a pause menu open.

## Where the source lives

The corresponding source for the build is the `v7-mega-all` branch at
`e22bf87`. It is GPLv3; if you redistribute the package, provide the source
or a written offer valid for three years. The package's `SOURCE.txt` names
the branch and commit.
