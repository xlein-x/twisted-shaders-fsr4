# Twisted Shaders + AMD FSR 4.1.2

Twisted Shaders with AMD FSR 4.1.2 upscaling (FidelityFX SDK 2.4.0) ported in.

## Versions

The patch replaces the Twisted Shaders DLL, so each build only works with the Twisted Shaders version it was built from.

| Twisted Shaders | Source in this repository |
|---|---|
| 1.1.0 | `main` branch, tag `v1.1.0-fsr4.1.2-r2` |
| 1.0.2 | tag `v1.0.2-fsr4.1.2-r2` |

The tags without `-r2` are the first releases, which crash when a flat paper map is opened (see Changes).

## Sources

| Part | Source |
|---|---|
| Twisted Shaders | https://github.com/TwistedModding/Twisted-Shaders, tags `ts-v1.1.0` and `ts-v1.0.2` |
| FSR 4.1.2 | https://github.com/5235aa-web/skyrim-community-shaders, branch `feat/fsr4-upscaling`, commit `20100251` |

## Changes

- The FSR4 commit was cherry-picked onto `ts-v1.0.2`, and the result onto `ts-v1.1.0`. The Upscaling code is the same in both Twisted versions, so the 1.1.0 port applied without conflicts. On 1.0.2, everything merged cleanly except:
  - `src/Features/Upscaling/DX12SwapChain.h`
  - `src/Features/Upscaling/DX12SwapChain.cpp`
- How the conflicts were resolved:
  - Twisted's DLSS-G back buffer ring (`kMaxBackBuffers` = 5) and `CreateSwapChainDirect` are kept.
  - FSR4's separate upscale command list ring (`kMaxUpscaleInFlight` = 3) is added, together with `CreateSharedFence`, `CreateHeadlessInterop`, `BeginUpscaleCommandList`, `EndUpscaleCommandList` and `WaitForUpscaleIdle`.
- Twisted-specific fix: `CreateHeadlessInterop` reuses a D3D12 device and queue already created by the DLSS-G probe on NVIDIA GPUs. The original FSR4 code replaced that device.
- Twisted bug fix: `ScreenSpaceGI::DrawSSGI` no longer crashes when the world map opens with a flat paper map mod (FlatMapMarkersSSE, for example FWMF) and the experimental HQ Specular IL option off. It cleared a texture that only exists while that option is on.
- FidelityFX SDK 2.4.0 headers are in `include/FidelityFX/`.
- AMD SDK 2.4.0 runtime DLLs are in `features/Upscaling/Shaders/Upscaling/FidelityFX/`.

## Required downloads

Two DLLs are over GitHub's 50 MB recommended file size, so they are not in this repository. Download them from their official sources and put them at the paths below before building:

| File | Version | Download (official source) | Put it in |
|---|---|---|---|
| `amd_fidelityfx_upscaler_dx12.dll` | 4.1.2.4555 (AMD FidelityFX SDK v2.4.0) | https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/raw/v2.4.0/Kits/FidelityFX/signedbin/amd_fidelityfx_upscaler_dx12.dll | `features/Upscaling/Shaders/Upscaling/FidelityFX/` |
| `nvngx_dlss.dll` | 310.9.16 (NVIDIA DLSS SDK v310.9.16) | https://github.com/NVIDIA/DLSS/raw/v310.9.16/lib/Windows_x86_64/rel/nvngx_dlss.dll | `features/Upscaling/Shaders/Upscaling/Streamline/` |

SHA-256, to check the downloads:

```
aad4fccccb29084a655f9a4f9f613bd22c8c03fb4a0f8840148cc6543b4ccace  amd_fidelityfx_upscaler_dx12.dll
d00b5b0ab29c3ca101b70c3a5ecb3a01b7ef33766a3383a28a18623083e6123e  nvngx_dlss.dll
```

In PowerShell, from the repository root:

```powershell
Invoke-WebRequest "https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/raw/v2.4.0/Kits/FidelityFX/signedbin/amd_fidelityfx_upscaler_dx12.dll" -OutFile "features/Upscaling/Shaders/Upscaling/FidelityFX/amd_fidelityfx_upscaler_dx12.dll"
Invoke-WebRequest "https://github.com/NVIDIA/DLSS/raw/v310.9.16/lib/Windows_x86_64/rel/nvngx_dlss.dll" -OutFile "features/Upscaling/Shaders/Upscaling/Streamline/nvngx_dlss.dll"
Get-FileHash features/Upscaling/Shaders/Upscaling/FidelityFX/amd_fidelityfx_upscaler_dx12.dll, features/Upscaling/Shaders/Upscaling/Streamline/nvngx_dlss.dll
```

## Build

Download the two DLLs above first, then follow the main `README.md` (`cmake --preset ALL`, then `cmake --build --preset ALL`).

With MSVC 14.52 (VS 2026), set `CXXFLAGS=/wd4324` before configuring. Otherwise `/WX` turns warning C4324 in `GrassCollision.h` into an error. That warning comes from the Twisted code, not from this port.

## Installing (MO2)

1. Install Twisted Shaders 1.1.0 or 1.0.2.
2. Use the build that matches that Twisted version. Install `SKSE/Plugins/CommunityShaders.dll` and `Shaders/Upscaling/FidelityFX/*.dll` from the build as a separate mod that overrides Twisted Shaders.
3. Do not use the original `CommunityShaders-FSR4.1.2Patch` together with this. Its DLL is built on Community Shaders and breaks Twisted's shaders.

FSR 4.1.2 needs an AMD RX 6000/7000/9000 GPU or a supported Ryzen AI APU. Other GPUs fall back to FSR 3.1.

## Credits

All the real work belongs to these authors. This repository only combines their code.

- **Twisted Shaders** by **TwistedModding**: the base of this port.
  - Source: https://github.com/TwistedModding/Twisted-Shaders
  - Nexus Mods: https://www.nexusmods.com/skyrimspecialedition/mods/199664
- **Community Shaders – AMD FSR 4.1.2 Patch** by **5235aa-web**: the FSR 4.1.2 integration (DX12 FSR 4.x upscaling, headless DX11–DX12 interop, FSR 3.1 fallback).
  - Source: https://github.com/5235aa-web/skyrim-community-shaders/tree/feat/fsr4-upscaling
  - Nexus Mods: https://www.nexusmods.com/skyrimspecialedition/mods/202047
- **Community Shaders** team and contributors: the project both of the above are built on. https://github.com/community-shaders/skyrim-community-shaders
- **Bottled Shaders** (InTheBottle) and **Open Shaders** (Alan Tse and contributors): features that Twisted Shaders includes. https://github.com/InTheBottle/Bottled-Shaders and https://github.com/alandtse/open-shaders
- **AMD**: FidelityFX SDK 2.4.0 (FSR 4.1.2).
- **NVIDIA**: DLSS and Streamline.

Port by xlein-x.

## License

GPL-3.0 with the Community Shaders exceptions (see `COPYING.txt` and `EXCEPTIONS.md`). The AMD FidelityFX DLLs are under their own license (`license.md`).

Not affiliated with or endorsed by the Twisted Shaders, Community Shaders or AMD teams.
