# Antonio Rosario Intilisano

**Automotive middleware engineer in Turin, Italy, working on [Eclipse S-CORE](https://eclipse.dev/score/) at [ETAS](https://www.etas.com/en/).**

S-CORE is the open-source core software stack for software-defined vehicles, hosted by the Eclipse Foundation. Before that I was the first Product Owner of RTA-VRTE, ETAS's AUTOSAR Adaptive framework. My S-CORE work happens under my company account; this profile is for my personal projects.

[LinkedIn](https://www.linkedin.com/in/antonio-rosario-intilisano/) · [Benchmark results](https://intilinux-eng.github.io/scrample-pingpong-bench/) · [Notes on S-CORE internals](https://github.com/intilinux-eng/scrample-pingpong-bench#my-notes)

## Featured: how fast is S-CORE's zero-copy IPC?

**[scrample-pingpong-bench](https://github.com/intilinux-eng/scrample-pingpong-bench)** measures how long `score::mw::com` takes to get a message to another program and back. C++, Bazel, Google Benchmark.

| Round trip | 64 B | 10 MiB |
|---|---|---|
| One process | 6.7 µs | 6.6 µs |
| Two processes | 13.6 µs | 13.3 µs |

A message 160,000 times bigger takes the same time, because only a reference changes hands. <sub>S-CORE v0.5.0-alpha, Ryzen 9 7940HS, pinned cores, normal scheduler, payload not written. The code already builds against v1.0.0; those measurements come next.</sub>

- [The charts, explained](https://intilinux-eng.github.io/scrample-pingpong-bench/)
- [How LoLa moves a sample without copying it](https://github.com/intilinux-eng/scrample-pingpong-bench/blob/main/docs/05-lola-internals.md)
- [Benchmark design: every decision, and the mistake it avoids](https://github.com/intilinux-eng/scrample-pingpong-bench/blob/main/docs/03-benchmark-design.md)

## Open source contributions

| Project | Contribution | Status |
|---|---|---|
| **Linux kernel** | [acer-wmi: power button support for the Acer Swift 3](https://git.kernel.org/torvalds/c/c7a437fdd6e794290082cd19808627c661e15c5d) | merged, Linux 4.18 |
| **KDE Frameworks** (KIO) | [DesktopExecParser: add acceptsFiles()](https://invent.kde.org/frameworks/kio/-/merge_requests/2559) | under review |
| **KDE Plasma** | [Task manager: open recent folders with the app that recorded them](https://invent.kde.org/plasma/plasma-desktop/-/merge_requests/4231) | under review |
| **Visual Studio Code** | [Linux: publish recent workspaces to the desktop](https://github.com/microsoft/vscode/issues/348335) | proposal |

## Other projects

- **[iaw-scan-3](https://github.com/intilinux-eng/iaw-scan-3)**: diagnostics and data logging for 1990s Fiat, Lancia and Alfa Romeo engines (Marelli IAW ECUs) over a K-line cable. C#, fork of IAW Scan 2.
- **[LocalHome](https://github.com/intilinux-eng/LocalHome)**: home automation without the cloud, running in a real two-zone apartment. Shelly over local MQTT, Python, Flask, Qt.
- **[vscode-recent-workspaces-linux](https://github.com/intilinux-eng/vscode-recent-workspaces-linux)**: recent VS Code workspaces in the KDE Plasma taskbar. It led to the KDE and VS Code changes above. Python.
- **[icloud-sync](https://github.com/intilinux-eng/icloud-sync)**: two-way iCloud Drive sync on Linux, built on rclone bisync. Python.
- **[netlog](https://github.com/intilinux-eng/netlog)**: your network traffic explained in plain sentences. Python, Scapy.

## Background

- **ETAS** (2018 – today): first Product Owner of RTA-VRTE and of the [VSPS](https://www.etas.com/en/products-services/vehicle-software-platform/vehicle-software-platform-suite/) Experience Package; now Eclipse S-CORE.
- **Teoresi**, for CNH Industrial / IVECO (2015 – 2018): testing and validation of embedded Linux telematics units. Yocto on i.MX6, CAN/J1939, UDS, OTA updates.
- **University of Catania** (2012 – 2015): PhD research on speech recognition and spoken dialog systems. Best paper award at CONTENT 2014.

**Tech:** C, C++, C#, Python, Java, Bash · AUTOSAR Adaptive, CAN, UDS · embedded Linux, Yocto · Bazel, CMake, Docker, systemd, Jenkins · Qt, KDE Frameworks · Scrum

Away from the keyboard: a 1990s Fiat Coupé 2.0 16v that I restored and drive (hence the ECU tool), valve hi-fi, and my bike.
