<p align="center">
  <img src="assets/orion-os-logo.jpg" alt="Orion OS" width="220" />
</p>

<h1 align="center">Orion OS</h1>

<p align="center">
  <strong>English</strong> | <a href="README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://sourceforge.net/projects/orion-os/files/3.0.2/">
    <img src="https://img.shields.io/badge/Download_Orion_OS_3.0.2-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="Download Orion OS 3.0.2 on SourceForge" />
  </a>
</p>

**Orion OS** is an independent, general-purpose Linux operating system built from scratch — engineered for speed, fluidity, stability, and everyday reliability. It is not derived from any other distribution, and it is designed to be a serious, ready-to-use system that gets out of your way and helps you get things done.

Built for real daily use: **work, gaming, creative editing, communication, development, and security** — all in one fast, clean environment.

- **Independent from the ground up**: Pure 64-bit (`x86_64`) architecture built from scratch with **SysVinit** and a custom-tuned Linux kernel (`7.4.0-orion-os`) focused on responsiveness and low overhead.
- **Zenith DE (Wayland)**: A native, modern, fluid desktop environment designed to keep your workflow smooth, distraction-free, and fast on everyday hardware.
- **Ready for Work & Creation**: Full productivity and creative workflows out of the box — documents, spreadsheets, digital painting, video/audio editing, and complete development toolchains (Java, Python, Qt6, VS Code, native compilers).
- **Ready for Gaming**: Built with gaming performance in mind, with compatibility layers and modern launchers ready to run your library smoothly (GE-Proton, Heroic, Epic Games Launcher, and native Linux titles).
- **Communication & Everyday Use**: Seamless browsing, messaging, and remote collaboration with your daily tools (Orion Browser, Discord, AnyDesk, and modern web apps) working as a dependable daily companion.
- **Orion App**: A unified app & package manager designed to make installing the vast majority of packages simple and effortless — bringing the software you need straight to your desktop without friction.
- **Security & Control**: Lean system footprint, transparent structure, signed releases (`SHA-256` + GPG manifests), and full ownership of your machine — no bloat, no forced telemetry, no surprises.

## Architecture Overview

Orion OS combines the simplicity and predictability of a classic scratch-built UNIX foundation with the polish of a modern desktop:

```text
Orion OS 3.0.1 (Zenith Edition)
├── Kernel       Linux 7.4.0-orion-os (x86_64, custom-built)
├── Init         SysVinit (Pure64, lean and predictable)
├── Desktop      Zenith DE (Wayland session)
├── Packages     orion-pkg & Orion App (unified software installation)
├── Toolchain    orion-toolchain (native compilers & dev stack)
├── Browser      Orion Browser
└── Releases     Signed ISO images with SHA-256 manifests & GPG keys
```

## Orion App

One of the standout features of Orion OS is **Orion App** — built to simplify daily software management and install the vast majority of the packages you need in one place. Even on an independent Linux system built from scratch, installing, updating, and managing apps stays practical, fast, and accessible for everyone.

## Built For

| Area | Focus |
| :--- | :--- |
| **Daily Use** | Fast boot, crisp UI, low resource usage, and a clean experience that simplifies your routine |
| **Work & Dev** | Compilers, IDEs, runtimes, Office suite, and reliable multitasking |
| **Gaming** | Low-latency kernel tuning, Wayland desktop, and Proton/launcher compatibility |
| **Editing & Media** | Creative tools, smooth graphics handling, and responsive desktop audio/video |
| **Communication** | Browsers, voice/chat, and remote desktop tools ready for teams and friends |
| **Security** | Minimal attack surface, independent base, and cryptographically signed releases |

## Public Repositories

| Repository | Description |
| :--- | :--- |
| [`orionos`](https://github.com/Filliall/orionos) | Main hub, overview, and core documentation for Orion OS |
| [`zenith-de`](https://github.com/Filliall/zenith-de) | Zenith DE desktop environment (Wayland) |
| [`orion-pkg`](https://github.com/Filliall/orion-pkg) | Package management for Orion OS |
| [`orion-lang`](https://github.com/Filliall/orion-lang) | Programming language for building reliable and efficient software |
| [`neuro-grid-theme`](https://github.com/Filliall/neuro-grid-theme) | KDE 6 desktop theme |

## Releases & Verification

Download the latest release on SourceForge:

<p>
  <a href="https://sourceforge.net/projects/orion-os/files/3.0.2/">
    <img src="https://img.shields.io/badge/SourceForge-Download_3.0.2-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="Download Orion OS 3.0.2 on SourceForge" />
  </a>
</p>

Official releases are distributed with checksum manifests (`*.sha256`) and detached cryptographic signatures (`*.asc` / `*.sig`) so every user can verify image integrity before installing.

## Official Sources & Trademark Policy

Official **Orion OS** ISO images are distributed **exclusively** through:

- **Official Website:** https://orionos.com.br/
- **Official SourceForge:** https://sourceforge.net/projects/orion-os/
- **DistroWatch** and its official references linking back to the sources above

> **Important Notice:**
> - Third parties are **not authorized** to publish modified or unofficial ISO builds using the **Orion OS** name, edition names, or official logo.
> - Images downloaded from unofficial third-party sources **do not receive support, updates, security fixes, or future features**.
> - **QuarksApps Teams** assumes **no responsibility** for security risks, damages, or issues caused by any Orion OS ISO downloaded outside the official channels listed above.

## License

This project is licensed under the **[MIT License](LICENSE)**.

You are free to **use, copy, modify, merge, publish, and distribute** this project, provided that you keep the original copyright notice and attribution reference (**Orion OS — QuarksApps Teams**).

> *Third-party components included in the operating system (such as the Linux kernel, GNU tools, Qt, and other packages) remain governed by their own respective licenses.*

## Links

- **Download (SourceForge):** https://sourceforge.net/projects/orion-os/files/3.0.2/
- **Website:** https://orionos.com.br/
- **Documentation:** https://orionos.com.br/
- **Support:** https://quarksapps.com/
- **GitHub:** https://github.com/Filliall/orionos

---

Developed and maintained by **QuarksApps Teams**.  
*Orion OS — Fast. Fluid. Independent. Built for your everyday life.*
