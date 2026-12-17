# Dual Wield Parrying NG - SKSE Menu Framework Integration

A version of the [Dual Wield Parrying SKSE](https://github.com/DennisSoemers/DualWieldParryingSKSE.git) with an in-game settings page in [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352), based on [Dual Wield Parrying NG](https://github.com/itahol/DualWieldParryingNG).

One DLL supports Skyrim SE 1.5.97, AE 1.6.x (including 1.6.1170) and AE 1.7.x (1.7.99+), through Address Library. It is built against [CommonLibSSE-NG](https://github.com/alandtse/CommonLibVR/tree/ng) 20.3.0.

## Key codes

Key codes follow SKSE and Skyrim's own numbering ([DXScanCodes](https://ck.uesp.net/wiki/Input_Script#DXScanCodes)): keyboard 0-255, mouse 256-265, gamepad 266-281. Mouse buttons are named as Skyrim names them in `Interface/Controls/PC/Mouse.txt`:

| Code | Button | INI alias |
|------|--------|-----------|
| 256 | Mouse Left (Mouse 1) | `lmb`, `mouse1` |
| 257 | Mouse Right (Mouse 2) | `rmb`, `mouse2` |
| 258 | Mouse Middle (Mouse 3) | `mmb`, `mouse3` |
| 259 | Mouse 4 | `mouse4` |
| 260 | Mouse 5 | `mouse5` |
| 261-263 | Mouse 6-8 | `mouse6`-`mouse8` |

These are the same codes SKSE's `Input` script and other SKSE plugins (Valhalla Combat, MCM keymaps) use, so one code means the same button everywhere.

## Requirements

- Any terminal of your choice (e.g., PowerShell)
- [Visual Studio Community 2022](https://visualstudio.microsoft.com/)
  - Desktop development with C++
- [CMake](https://cmake.org/)
  - Edit the `PATH` environment variable and add the cmake.exe install path as a new value
  - Instructions for finding and editing the `PATH` environment variable can be found [here](https://www.java.com/en/download/help/path.html)
- [Git](https://git-scm.com/downloads)
  - Edit the `PATH` environment variable and add the Git.exe install path as a new value
- [Vcpkg](https://github.com/microsoft/vcpkg)
  - Install vcpkg using the directions in vcpkg's [Quick Start Guide](https://github.com/microsoft/vcpkg#quick-start-windows)
  - After install, add a new environment variable named `VCPKG_ROOT` with the value as the path to the folder containing vcpkg

## User Requirements

- [Address Library for SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
  - Needed for SE/AE; AE 1.7.x needs Address Library v12 or newer (v13 for 1.7.104)
- [SKSE Menu Framework](https://www.nexusmods.com/skyrimspecialedition/mods/120352) (optional, for the in-game settings page)

This fork targets Skyrim SE/AE only. VR support is intentionally disabled in the CMake presets.

## Register Visual Studio as a Generator

- Open `x64 Native Tools Command Prompt`
- Run `cmake`
- Close the cmd window

## Clone and Build
Open terminal (e.g., PowerShell) and run the following command in the root folder to build the plugin:

```
git clone https://github.com/Drheisen1/DualWieldParryingNG-SKSEMenuFramework.git --recursive
cd DualWieldParryingNG-SKSEMenuFramework
.\BuildRelease.bat
```

You can target different presets like this:
```
.\BuildRelease.bat FLATRIM
```

#### AUTO_PLUGIN_DEPLOYMENT
* This option is default `"OFF"`
* Make sure `"AUTO_PLUGIN_DEPLOYMENT"` is set to `"ON"` in `CMakeUserPresets.json`
* Change the `DualWieldParryingNGOutputDir"` value to match your desired outputs, if you want multiple folders you can separate them by `;` is shown in the template example

When using custom preset you can call BuildRelease.bat with an parameter to specify which preset to configure eg:
`.\BuildRelease.bat FLATRIM-WITH-AUTO-DEPLOY`

When switching between different presets you might need to remove the build folder
