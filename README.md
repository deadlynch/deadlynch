## deadlynch

SysAdmin from Curitiba, Brazil. Windows and Linux infrastructure — Active Directory, RDS, file servers, networking.
I like the problems nobody else wants to touch, and I script anything I have to do twice.

Outside work I break old hardware and old games on purpose. Right now: making Terminal Reality's late-90s horror
games — Nocturne and the Blair Witch trilogy — run properly on modern PCs and Linux, with a Direct3D 9 renderer
written from scratch.

<p>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Vulkan-AC162C?style=flat-square&logo=vulkan&logoColor=white" />
</p>

### Infra stuff

- [**migrate-fileserver**](https://github.com/deadlynch/migrate-fileserver) — moves Windows shares one department at a
  time and keeps the NTFS ACLs, owners and share permissions. Robocopy alone forgets the share part.
- [**windows-deploy-pipeline**](https://github.com/deadlynch/windows-deploy-pipeline) — deploys over SMB with nothing
  but what Windows already has. No agent, no license, SHA256 on every file.
- [**dayzops**](https://github.com/deadlynch/dayzops) — runs a DayZ server on Linux from one YAML file. Apply, update,
  roll back if it breaks. Has tests and CI.
- [**dayz-ce-tool**](https://github.com/deadlynch/dayz-ce-tool) — edit the server's loot economy without opening a
  24,000-line XML.

### Games and old hardware

- [**nocturne-fix**](https://github.com/deadlynch/nocturne-fix) — unofficial patcher for **Nocturne** (1999) and the
  **Blair Witch Vol. 1–3** trilogy (same engine). Fixes the startup crash, the game clock that made every load take
  ages, and the CPU stuck at 100%; swaps the DirectX 7 renderer for a new Direct3D 9 one (up to 1920×1200, upscaled
  backgrounds) and fixes original bugs found on the way — a cutscene skip that froze forever, a sound crash. One
  ~3 MB exe, Windows and Linux (Wine). Reverse-engineered with Ghidra, no game files distributed.
- [**COGBox-linux**](https://github.com/deadlynch/COGBox-linux) — native Linux builds of Gears of War 1, 2, 3 and
  Judgment, based on [Shagg's COGBox](https://github.com/Shagg88/COGBox) (static recompilations of the Xbox 360
  games). No Wine or Proton: Vulkan, the COGBox launcher ported to Linux and online play through the COGBox server, in one AppImage. It also fixes Gears 2's
  new-area texture stutter and turns real occlusion culling back on in Gears 1, both sent upstream
  ([#532](https://github.com/Shagg88/COGBox/pull/532), [#533](https://github.com/Shagg88/COGBox/pull/533),
  [#534](https://github.com/Shagg88/COGBox/pull/534)).
- [**phenom-kernel-patches**](https://github.com/deadlynch/phenom-kernel-patches) — local amdgpu kernel patches for my
  old gaming PC. One of them weakens a security check and was rejected upstream, so read the caveats first.
- [**DOOM-Project**](https://github.com/deadlynch/DOOM-Project) — id Software's original DOOM source, building on
  modern Linux.

Also merged upstream: a Linux fiber stack fix in [TotK Recomp](https://github.com/valentderah/totk-pc-recomp/pull/762).

### Small tools

- [**cecierj-downloader**](https://github.com/deadlynch/cecierj-downloader) — downloads the CECIERJ/CEDERJ Computer
  Systems video lectures, keeping the folders by semester and subject. For personal study.

Made with Claude Code. Every number I post was measured on real hardware — if I didn't measure it, I don't claim it.

Thanks to Shagg and the COGBox contributors, the rexglue SDK, valentderah, and everyone behind the original projects.
