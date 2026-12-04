# 01: Survey (2026-12-03)

## Files

- Base game (Western, NIS America) plus update v393216, combined into one `.nup` (6.4 GB). Originals: base 7.99 GB, update 838 MB.
- An Asian base game (`010085B01388A000`, Korean title "영웅전설 벽의 궤적: Kai", Clouded Leopard Entertainment) was in the folder first. It can't take the Western update, so it wasn't used.

## Code

| Module | Build ID | Loaded |
|---|---|---|
| `main` | `c451a5adcc2ebb581d40c1bfc51ddfcd` | yes |
| `subsdk0`, `subsdk1` | NVIDIA's Vulkan and OpenGL drivers | no |
| `subsdk2` (NintendoSDK_movie) | `f8d104d0506dd81b8ded236fe0f9e9f2` | yes |
| `sdk` | `7c061c742df3aab3f0d5522ea5cb89a2` | yes |

- Same engine as Trails from Zero (`01001920156C2000`): DXVK 1.9.1 linked into `main`, `nninitStartup` with the same steps. `sdk` and movie module IDs match Zero's; `main` differs.
- `main` imports only `vkGetInstanceProcAddr`, so it uses Peanuts' guest Vulkan path. DXVK builds SPIR-V at run time from the DXBC in `pcshader/`, so there's no shader split and no shader library in the pack (pack 28.6 MiB).
