# Artifex

Open-source software for Linux that runs on your own computer, doesn't watch you, and doesn't need a subscription.

Artifex is the answer to a few of my annoyances: no CAD program on Linux I liked, car tuning tools that only ran on Windows and limited versions on Linux, and alternating amongst several Desktop Environments just to settle. So I'm building the pieces with some help from Claude, and they fit together: an operating system, the desktop it runs, a CAD program, a tuning tool, a security watcher, a local assistant, and a few tools I needed along the way.

Everything is written to be quick on modest hardware, down to a Raspberry Pi (hopefully, yet to test: Pi3 & Pi5) where it makes sense. Most of it is Rust. I design and test it on my own machines.

## Start here

| Project | What it is |
| --- | --- |
| [Labyrinth OS](https://github.com/Artifex-Technologies/Labyrinth_OS) | A Linux distro for everyday use and gaming, with privacy built in. |
| [Yggdrasil](https://github.com/Artifex-Technologies/Yggdrasil) | Labyrinth's desktop, in Rust, with its own Wayland compositor. |
| [Heimdall](https://github.com/Artifex-Technologies/Heimdall) | Watches the computer for trouble: network, files, programs. |
| [Daedalus CAD](https://github.com/Artifex-Technologies/Daedalus_CAD) | SketchUp-style CAD for Linux. |

## Also here

| Project | What it is |
| --- | --- |
| [Icarus](https://github.com/Artifex-Technologies/Icarus) | Vehicle diagnostics, testing and tuning for Linux. |
| [Sarina](https://github.com/Artifex-Technologies/Sarina) | A local AI assistant that runs on your own computer. |
| [Limbo](https://github.com/Artifex-Technologies/Limbo) | Sandboxes, so Windows and untrusted programs run without touching the rest. |
| [Kairos](https://github.com/Artifex-Technologies/Kairos) | Frame generation for games, as a Vulkan layer. Early prototype. |
| [Norn](https://github.com/Artifex-Technologies/Norn) | Quick yes/no and choice decisions about a text, on the CPU. |
| [LykanOS](https://github.com/Artifex-Technologies/LykanOS) | A security-focused Arch-based distro. |
| [Argus App](https://github.com/Artifex-Technologies/Argus_App) and [Argus Firmware](https://github.com/Artifex-Technologies/Argus_Firmware) | A qFlipper app and custom firmware for the Flipper Zero. |

## Get involved

Testers, bug reports and fixes are all welcome. Open an issue or a discussion on whichever project you care about. Some of it is still rough, and I'd rather hear about it.

If you'd like to support the work, you can [sponsor me on GitHub](https://github.com/sponsors/ChymaeraLabs); sponsors are thanked in [SPONSORS.md](https://github.com/Artifex-Technologies/.github/blob/main/SPONSORS.md). Everything stays free and open source either way.

Licensed MPL-2.0 unless a repo says otherwise.
