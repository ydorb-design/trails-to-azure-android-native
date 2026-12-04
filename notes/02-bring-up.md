# 02: Bring-up on the AYN Thor (2026-12-04)

Test app `dev.nxnative.android.peanutstest`, built from upstream `dev` abd711af (0.1.11) plus Trails from Zero's two commits (the `vka_guest.c` fix and Zero's profile) and this profile. AYN Thor: Snapdragon 8 Gen 2 (Adreno 740), 12 GB, Android 13.

## Reused from Trails from Zero

Zero hit two crashes, and Azure has the same code, so both fixes were applied before the first run:

1. **Heap too small.** Zero first copied Trails in the Sky's 128 MB memory and aborted in `nninitStartup` (`SetHeapSize` asked for about 3.2 GB). Fix: Zero's memory keys, `mem_reserve 0x140000000`, `mem_alias 0x50000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000`, `sys_resource 0x1000000`. Azure's log: 3.14 GB heap in the 3.25 GB region.
2. **Crash after the DXVK swapchain** (SIGSEGV pc=0). The game makes its Vulkan device twice, and Peanuts kept the physical device of the last one. Fix in `dm/gfx/vk_android/vka_guest.c`, now in PR #1691. Azure wasn't run without it.

## Runs

| Driver | Length | Result |
|---|---|---|
| Turnip Gen8 V39-patched (Mesa 27.0.0-devel) | about 12 min, 43,125 frames | 60 fps (p50 16.62, p95 18.88, longest 163.61 ms), no crash. Several battles, 5 saves, one movie (331/331 frames). 2 tiny audio gaps |
| Qualcomm system driver (build 69e13475cb) | about 5 min, 17,682 frames | 60 fps (p50 16.62, p95 18.88), no crash. Home and back works; longest frame 2,576 ms during that trip. 4 tiny audio gaps |

## Log warnings (harmless)

- `[RED]` first swapchain: 5 Android images for the guest's 4. Zero has it too; the game then makes another with 4.
- `[RED]` a tool not yet available on Android.
- A few movie player errors at one point; the movie still finished.

## Not tested

Frame-rate caps, game speed, memory peak. Mac and iPhone. No companion.

## PR checker notes

- It wants the dependency line as `Depends on: #1691`.
- It warns nothing reads `guest_vulkan`. False alarm: the pack script and app build use it, and Hades has it too.
