# Add The Legend of Heroes: Trails to Azure (0100FBE015910000)

A new profile for the Western release, update v393216 (SDK 22.2.8). The game draws with Direct3D 11 through DXVK 1.9.1 on Vulkan, so it uses the guest Vulkan path and needs no shader library. Main build ID from the log: `c451a5adcc2ebb581d40c1bfc51ddfcd`.

Depends on: #1691

That PR (Trails from Zero) has the `dm/gfx/vk_android/vka_guest.c` change (the physical device of each Vulkan device). Azure makes two devices as Zero does; it was not run without that change. The first two commits are from #1691; please review only the last one (e4b62d29).

## Tested (AYN Thor, 2026-12-04, abd711af (0.1.11) plus the Zero change and this profile)

- Turnip Gen8 V39-patched: 43,125 frames, about 12 minutes, p50 16.62, p95 18.88, longest 163.61 ms, no crash. Several battles (as the tester reports), saves written, one movie.
- System driver (Qualcomm 69e13475cb): 17,682 frames, about 5 minutes, p50 16.62, p95 18.88 ms, no crash. Home and back works; the longest frame, 2,576.30 ms, is in the same 30 seconds as that trip.
- Memory keys are Trails from Zero's; the log says a 3.14 GB heap in the 3.25 GB region.
- No vk_pipelines.keys was written on either driver; the game uses the guest Vulkan path. Logs for both runs attached.

## Not tested

- Game speed, frame-rate caps and the memory peak not measured. Mac and iPhone not run. No companion.

<!-- Attach: ~/azure-work/logs/0100FBE015910000-20261204-110134.log (Turnip), ~/azure-work/logs/0100FBE015910000-20261204-111406.log (system driver). No keys files. -->
