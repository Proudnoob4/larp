# Our larp fork (local only)

Goal (set by the user, 2026-12-05): GTA VI's Xbox Series X build on this PC at **60 fps or more,
with no crashes, as a Series X, with no frame generation**.

## Where things are

- Source: this repository. Working checkout: `J:\Temp\opencode\larp_extras_test`
  (remotes: `fork` = Proudnoob4/larp, `upstream` = larpcity/larp, `origin` = the local
  bundle `C:\Games\Grand Theft Auto 6\larp\tools-src\larp-v7-extras-sas.bundle`). Fork
  updates are made in a worktree (e.g. `J:\Temp\opencode\larp_fork_update`) and pushed
  to `fork/main`. `c36bd4a` is larp exactly as received (src.zip); our commits sit on
  top of it.
- Play package: `C:\Games\Grand Theft Auto 6\larp`. `bin\larp.exe` is the praised
  GIMZZY V4 build (`larp.v7-mega-dlss5-kbm-gimzzy404.exe` lineage, SHA-256
  `1E6F31FD8EE374B0C8206481B9963F1528D3365B8552B6C2810520EF1D7629A2`, 20,993,024 B);
  the named rollback exes (`bin\larp.v7-mega-dlss5-kbm-*.exe`) sit beside it. Settings
  are in `options.ini`, logs in `logs\`. Package staging:
  `J:\Temp\opencode\larp-v7-build\LarpV7`; shipped package and 60 s video:
  `J:\Temp\opencode\dist\LarpV7-GIMZZY404.zip` and
  `LarpV7-GIMZZY404-gameplay-60s.mp4`.
- The user starts the game with `C:\Games\Grand Theft Auto 6\GTAVI.exe`. `GTAVI.cfg`
  names `victory=C:\Games\Grand Theft Auto 6\larp\gta6-larp.exe`, which starts
  `bin\launch.ps1`, which starts `larp.exe`.
- NVIDIA profile kit: gone with `C:\Tools\larp-dev` (measured 2026-12-08).
  `larp.exe nv-profile --mb 2048` from an Administrator shell replaces `check.cmd` /
  `apply.cmd`; the setting was read back for every `larp.exe` path on 2026-12-05.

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

## Run of 12:29-13:17 (60 fps cap, diagnostics off, the NVIDIA setting on)

- **It ran 47 minutes with no device loss.** The 4 earlier runs without the setting lost the device
  after about 3-7 minutes. The user called it "very good". It ended at 13:16:46 with exit
  `0x80000003`.
- **The end was the title's own watchdog.**
  - At 13:16:14, frames stopped. No thread of ours was waiting, paging was low, and the GPU was at
    0%.
  - 32 s later, a title thread from the same code as the sleeping watchdog thread
    (title+0x2215b0b / +0x2215c35, started at +0x2215ea0) wrote to address 0, and Breakpad
    reported it.
  - The stack dump would have come at 60 s, too late. `launch.ps1` now sets `LARP_STALL_S=8`
    (dump at 24 s).
- **Memory:** sampled every 5 s (`logs\sampler-20261205-122314.csv`).
  - larp's private memory had a median of 31 GB and a maximum of 36 GB. Its working set was about
    13 GB.
  - Free RAM had a median of 2.1 GB.
  - Hard faults had a median of 2,249/s, with 242 of 463 samples above 2,000/s and a peak of
    108,735/s.
  - This paging fits the audio stutter the user heard. Other programs hold about 15 GB with the
    game closed.
- **GPU:** utilization had a median of 92%, and VRAM was 14.1 of 15 GB. The log's "ms on the GPU"
  figure does not show this load.
- **The user's bugs:**
  - Audio stutters from about halfway through.
  - Boxy visual glitches on the first package-collecting mission and a few other objects.
- **The user's direction:** a stable 30 fps first, then work up and fix the bugs. `frame_rate = 30`
  is set.

## Next

1. **Crash A/B.** Run at 60 fps with diagnostics off and the setting on. The setting is the only
   change from the 10:41 and 10:46 runs, which both crashed.
   - While it plays, `J:\Temp\opencode\larp_bench\larp_sampler.ps1` writes `logs\sampler-*.csv`:
     memory, pagefile, hard faults and VRAM every 5 s.
2. **If it still crashes:** do one run at 30 fps. After that, test tile-mapping churn: `sparse.rs`
   `IDLE_US`, and making the buffers whole instead of reserved.
3. **60 fps and above:** find where the other ~26 ms of a 33 ms frame goes: the title's threads,
   larp's HLE, or waits. Use Tracy (feature `tracy`) or an ETW sampling trace.

## 2026-12-08: upstream v1.2.5 merge

- `main` now includes upstream `6e1c82a` (v1.2.5) as an ancestor. The fork had
  been 750 commits behind; most of the fork's 15 commits (DRED, title watchdog,
  stack dumps, Agility, byte views, shader-replace guard) are now upstream.
- Kept fork-only: `LARP_INPUT_RECORD` / `LARP_INPUT_REPLAY`, DRED
  auto-breadcrumbs and page-fault data on by default (unless
  `LARP_D3D12_DRED=0`/`off`), and these notes.
- The merge took upstream's newer implementation for the shared features.
  `cargo check -p larp --release` and `cargo test -p larp --release` pass
  (75 unit + 3 shader-source tests).
- Next: run the merged build on the 4080, confirm the 60 fps / stability
  results, then re-measure the GIMZZY shader set against the new base. See
  [docs/gimzzy-v7-build-notes.md](docs/gimzzy-v7-build-notes.md).
