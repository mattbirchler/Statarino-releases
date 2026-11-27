<img src="docs/icon.png" width="96" alt="Statarino icon">

# Statarino

A system monitor for the Mac menu bar. One menu bar item shows the numbers you choose, and a click opens the detail.

**[Download Statarino](https://github.com/mattbirchler/Statarino-releases/releases/latest/download/Statarino.dmg)**

Open the disk image and drag Statarino to your Applications folder. It needs macOS 26 or later, and runs on Apple silicon and Intel Macs.

<img src="docs/menubar.png" width="271" alt="The Statarino menu bar item showing a CPU graph, CPU percent and network speeds">

## What it shows

- **CPU:** total, user and system, a history graph, usage for each core, and the busiest processes.
- **Network:** upload and download speeds, totals for today, and traffic for each app.
- **Memory:** how much is used and by what, pressure, swap, and the processes using the most.
- **Disk:** free space on every drive, and read and write speeds.
- **GPU:** how busy it is, and its memory.
- **Battery:** charge, time remaining, power draw and cycle count.

<img src="docs/dropdown.png" width="372" alt="The Statarino dropdown with CPU and network sections open">

## Make it yours

- Pick from 22 menu bar widgets: numbers, bars and history graphs. Each keeps a fixed width, so your menu bar never shifts as values change.
- Five color schemes, in dark or light.
- Fold any section of the dropdown down to its headline numbers.

## Light on your Mac

Statarino uses well under one percent of a single processor core, and only measures per-app details while the dropdown is open.

## Updates and privacy

Statarino checks this repository about once a day for a new version and asks before it installs anything. You can turn that off in Settings. It sends nothing else anywhere: no analytics and no account.

This repository holds the downloads and the update feed (`appcast.xml`). Releases are signed and notarized by Apple.
