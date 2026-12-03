## Crimson Desert Modding Tools & Runtime Infrastructure

I build Windows desktop tooling and native modding infrastructure for *Crimson Desert*, covering reverse-engineering, asset pipelines, and cross-patch runtime stability.

### Projects

#### [Crimson Desert Mod Workbench (CDMW)](https://github.com/Ratty123/CDMW-Full)
Windows desktop workbench for asset and content modding: archive browsing, item creation, 3D mesh, material, and texture editing, socket and animation tools, localization editing, and DMM mod packaging.
- **Stack:** Python (PySide6), Rust, C++, C#
- **Links:** [Releases](https://github.com/Ratty123/CDMW-Full/releases) · [Wiki](https://github.com/Ratty123/CDMW-Full/wiki) · [Nexus Mods](https://www.nexusmods.com/crimsondesert/mods/826)

#### [Crimson Desert Address Library (CDAL)](https://github.com/cdal-dev/CDAL)
Versioned address database and native modding runtime for `CrimsonDesert.exe`, keeping native and script mods working across game updates through stable IDs and a shared hook manager. Includes **BSX** (plugin loader and game events), **BSX Lua** (sandboxed Lua scripting, `tweaks.json` packs, and Visual Flow), and **CDAL Studio** (desktop app and CLI for porting, building, and inspecting mods).
- **Stack:** C/C++, Rust, Python, Lua, TypeScript (Tauri / Svelte)
- **Links:** [Releases](https://github.com/cdal-dev/CDAL/releases) · [CDAL & BSX Hub](https://cdal-dev.github.io/status/) · [Docs](https://github.com/cdal-dev/CDAL/blob/main/docs/README.md)

### Focus Areas

- Binary reverse-engineering, signature scanning, and versioned address resolution
- Native C/C++ runtimes, function hooking, and Lua script-extender architecture
- Game archive tooling, 3D mesh and texture pipelines, and standalone Windows desktop apps

### Community & Support

- [Discord](https://discord.gg/Ucyp39ayUX) for CDMW and CDAL updates, troubleshooting, and mod-author discussion

If my tools save you time or help with your mods, you can support ongoing development on Ko-fi:

[![Support on Ko-fi](https://img.shields.io/badge/Support%20on%20Ko--fi-ratrider-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/ratrider)
