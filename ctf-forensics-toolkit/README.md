<div align="center">

# 🕵️‍♂️ CTF Forensics Toolkit

### Command-first reference for Digital Forensics & Media/Metadata CTF challenges

*Know exactly what to run next — from `file` to flag.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)
[![Maintained](https://img.shields.io/badge/Maintained-yes-success.svg)](#)
[![Scope](https://img.shields.io/badge/Scope-CTF%20%2F%20Authorized%20Use%20Only-blue)](#-legal--scope)
[![Awesome](https://img.shields.io/badge/Awesome-%F0%9F%94%A5-black)](#)

<p>
<a href="#-quick-start">Quick Start</a> •
<a href="#-whats-inside">What's Inside</a> •
<a href="#-core-workflow">Workflow</a> •
<a href="#-tool-arsenal">Tools</a> •
<a href="#-contributing">Contributing</a>
</p>

</div>

---

> ⚠️ **Legal & Scope**: Everything here targets CTF competitions and evidence/systems you own or are explicitly authorized to analyze. Do not use these techniques against systems or data you don't have permission to access.

## ✨ Why This Repo

Most forensics cheatsheets are walls of commands with no order. This one is organized by **decision point** — at every stage of an investigation, you know exactly which command answers your current question, not just that the command exists.

| | |
|---|---|
| 🧩 **Command-first** | Every technique comes with the exact CLI invocation, not just a tool name |
| 🧭 **Workflow-ordered** | Structured around *Identify → Preserve → Acquire → Analyze → Timeline → Report* |
| 🖥️ **OS-complete** | Full Windows artifact map (registry, event logs, SRUM, shellbags) + Linux equivalents |
| 🎧 **Media-complete** | Image/audio/video/text steganography, EXIF/GPS, and GEOINT in one place |
| 🌐 **Translated & consolidated** | Originally compiled as working notes, now structured as a public reference |

## 🚀 Quick Start

The first five commands to run on **any** unidentified CTF file:

```bash
file target
exiftool target
strings -n 6 target | grep -iE "flag|ctf|\{"
binwalk target
xxd target | head
```

Then jump to the relevant guide below based on what `file` tells you.

## 📚 What's Inside

<table>
<tr>
<th>Guide</th>
<th>Covers</th>
</tr>
<tr>
<td><a href="docs/digital-forensics-notes.md"><b>Digital Forensics Notes</b></a></td>
<td>

Evidence acquisition & chain of custody · Sleuth Kit disk analysis · File carving (`foremost`/`scalpel`/`photorec`) · Timeline analysis (Plaso/mactime) · **Windows artifacts** (registry, event logs, prefetch, shellbags, SRUM, Amcache) · **Linux artifacts** (auth logs, cron, SSH, SUID)

</td>
</tr>
<tr>
<td><a href="docs/media-metadata-forensics.md"><b>Media & Metadata Forensics</b></a></td>
<td>

Photo EXIF/GPS & steganography (`zsteg`, `steghide`, StegSolve) · Audio spectrogram/DTMF/Morse/SSTV · Video frame & stream extraction · Text/zero-width/whitespace stego · Document metadata (PDF/Office) · Geolocation (GEOINT) methodology

</td>
</tr>
</table>

## 🧭 Core Workflow

```mermaid
flowchart LR
    A[Identify] --> B[Preserve]
    B --> C[Acquire]
    C --> D[Analyze]
    D --> E[Timeline]
    E --> F[Report]
```

1. **Identify** — what evidence exists (disk image, RAM dump, pcap, log, mobile backup, file)
2. **Preserve** — keep the original untouched, hash it, work only on a copy
3. **Acquire** — image/dump in a read-only manner
4. **Analyze** — file system, memory, network, logs, artifacts
5. **Timeline** — arrange events chronologically
6. **Report** — document findings, methods, commands, and hashes

## 🗂 Repository Structure

```
ctf-forensics-toolkit/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── docs/
    ├── digital-forensics-notes.md
    └── media-metadata-forensics.md
```

## 🛠 Tool Arsenal

<details>
<summary><b>Disk & Memory Forensics</b></summary>
<br>

`sleuthkit` · `autopsy` · `volatility3` · `plaso` · `regripper` · `dc3dd`/`ewfacquire`/`ddrescue` · `hashdeep`

</details>

<details>
<summary><b>File Carving & Recovery</b></summary>
<br>

`foremost` · `scalpel` · `photorec` · `bulk_extractor` · `binwalk` · `testdisk`

</details>

<details>
<summary><b>Media & Steganography</b></summary>
<br>

`exiftool` · `zsteg` · `steghide` / `stegseek` · `outguess` · `StegSolve` · `Sonic Visualiser` · `sox` · `multimon-ng` · `qsstv`

</details>

<details>
<summary><b>Windows-Specific</b></summary>
<br>

Eric Zimmerman tools (`PECmd`, `MFTECmd`) · `chainsaw` · `hayabusa` · `samdump2` · `hashcat`

</details>

<details>
<summary><b>General Analysis</b></summary>
<br>

`yara` · `ffmpeg` · `sqlite3` · `CyberChef` · `oletools`

</details>

## 🏆 Use Cases

- **CTF competitions** — DFIR and forensics category challenges (picoCTF, HackTheBox, CyberDefenders-style)
- **Authorized incident response** — structured first steps for disk/host triage
- **Learning DFIR** — a sequenced path from "unknown file" to "documented finding"

## 🤝 Contributing

Contributions are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). In short:

1. Fork the repo
2. Add your command/technique in the right workflow section (keep it command-first and concise)
3. Open a PR with a short note on when/why to use it

## 📄 License

Released under the [MIT License](LICENSE) — use freely, attribute if you fork.

---

<div align="center">

If this saved you time in a CTF, consider ⭐ **starring the repo** — it helps others find it.

</div>
