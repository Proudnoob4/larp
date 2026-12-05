# Our larp fork (local only)

Goal (set by the user, 2026-12-05): GTA VI's Xbox Series X build on this PC at **60 fps or more,
with no crashes, as a Series X, with no frame generation**.

## Where things are

- Source: this repository, `C:\Tools\larp`. `c36bd4a` is larp exactly as received (src.zip); our
  commits sit on top of it.
- Play package: `C:\Tools\larp-dev`. `bin\larp.exe` is `target\release\larp.exe` built from `8a1ced9`.
  Settings are in `options.ini`, and logs in `logs\` (`play.log` is the newest run).
- The user starts the game with `C:\Games\Grand Theft Auto 6\GTAVI.exe`. `GTAVI.cfg` names
  `victory=C:\Tools\larp-dev\bin\gta6-larp.exe`, which starts `bin\launch.ps1`, which starts `larp.exe`.
- NVIDIA profile kit: `C:\Tools\larp-dev\nvidia` (`check.cmd`, `apply.cmd`, `cnf.nip`).

## The PC

- GPU: RTX 4080 16 GB.
- CPU: i5-13600K. P-cores are logical processors 0-11 and E-cores are 12-19.
- 32 GB RAM, Windows 10 19045.
- Pagefile: 67 GB. Its peak use since boot was 19.4 GB on 2026-12-05.

## Measured on 2026-12-05

### Crashes

- **Device lost in 3 of 4 runs, after about 3 to 7 minutes in the world**: 10:45, 10:50 and 11:22.
  - The 10:50 run's exit code, `0xC0000409`, came from larp stopping after the loss.
  - `GetDeviceRemovedReason` returned `0x887A0005`.
  - None of the diagnostics recorded anything: no TDR event, no DRED page fault, empty breadcrumbs,
    and no Aftermath dump ("the driver named no fault of the card").
- **The community fix was never in effect during those runs.** It is NVIDIA setting `0x001ABC0F = 0x40000000`
  on a profile holding `larp.exe`.
  - Profile Inspector had saved the profile and its apps, but no setting.
  - At 12:13 we set it through NVAPI DRS. Writing needs administrator rights (NVAPI -137 without them).
  - Reading it back confirmed the value for every `larp.exe` path. The tools are in `C:\Tools\larp-dev\nvidia`.

### What the setting does

Measured with `J:\Temp\opencode\larp_bench\vaprobe`, run as `vaprobe.exe` and as `larp.exe`:

- At device creation, the driver maps an extra 8.01 GB view into the process.
  That view costs no card memory and no commit charge.
- GPU address space does not change: D3D12 reports 40 bits, and reserved buffers can take 768 GB
  either way.
- Running GPU address space out removes the device with `0x887A0020` (driver internal error), not
  the `0x887A0005` larp gets. So plain address-space exhaustion is not the cause of our crash.
- larp's own reserved buffers are small: the ray-tracing positions pool is 512 MB, with 64 KiB
  chunks for structures.

### Freezes

- The 20 to 60 s freezes in the 11:22 run happened while the NVIDIA compiler was building pipelines
  and the title waited for them.
  - Those waits are by design (`pipeline/make.rs` `waits_for_all`).
  - The freezes were that long because `diagnostics = on` (Aftermath) makes the driver compile with
    debug info.
- **Keep diagnostics off for play.**

### Speed

The 10:46 run (60 fps cap, diagnostics off) gives the baseline:

| In the world | Median | p10 | p90 |
|---|---|---|---|
| fps | 29.9 | 27.0 | 37.5 |

- The median frame spent 5.3 ms preparing and 1.7 ms on the GPU, with 3,330 draws.
- It is CPU-bound.
- The title's threads already run on the P-cores: placement's default, `LARP_CORES=fast`, is
  confirmed in `play.log`.

## Next

1. **Crash A/B.** Run at 60 fps with diagnostics off and the setting on. The setting is the only
   change from the 10:41 and 10:46 runs, which both crashed.
   - While it plays, `J:\Temp\opencode\larp_bench\larp_sampler.ps1` writes `logs\sampler-*.csv`:
     memory, pagefile, hard faults and VRAM every 5 s.
2. **If it still crashes:** do one run at 30 fps. After that, test tile-mapping churn: `sparse.rs`
   `IDLE_US`, and making the buffers whole instead of reserved.
3. **60 fps and above:** find where the other ~26 ms of a 33 ms frame goes: the title's threads,
   larp's HLE, or waits. Use Tracy (feature `tracy`) or an ETW sampling trace.
