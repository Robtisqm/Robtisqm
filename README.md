<p align="center">
  <img src="assets/1banner.png" alt="Samsung Galaxy Note 10.1 running postmarketOS" width="75%" />
</p>

<h1 align="center">Robtisqm</h1>

<p align="center">
  Mainline Linux on Samsung Galaxy Note 10.1 (<code>p4note</code>) and other Exynos 4 devices &lt;3
</p>

---

## p4note — Samsung Galaxy Note 10.1 (GT-N8000/N8010)

Bringing modern mainline Linux to the Exynos 4412 tablet with postmarketOS and Arch Linux ARM.

| Repository | Description |
| --- | --- |
| **[p4note-kernel](https://github.com/Robtisqm/p4note-kernel)** | Linux 7.3.8 recipes, p4note patch set, armv7 config, Arch PKGBUILD and install scripts |
| **[exynos4](https://github.com/Robtisqm/exynos4)** | Linux fork with `exynos4/7.3.8` and `exynos4/7.1.1` branches: base snapshot + p4note/Exynos 4 patches |
| **[p4note-launcher](https://github.com/Robtisqm/p4note-launcher)** | kexec boot menu on the BOOT partition: multi-OS store, recovery, Explore, RNDIS shell/SSH |
| **[p4note-control](https://github.com/Robtisqm/p4note-control)** | GTK3/CLI status and control panel for postmarketOS: battery, CPU/GPU, temperatures, zram, USB modes |
| **[p4note-cpufreq](https://github.com/Robtisqm/p4note-cpufreq)** | CPU/GPU tuning scripts and DTB/FIMC-IS experiments |

### Status

- **Working:** audio and microphone, touchscreen, haptics, Wi-Fi/BT, RNDIS/OTG, 4 GiB zram with p13 writeback, CPU up to 1.7 GHz, GPU 440 MHz, panel rotation.
- **Known limitations:** suspend, camera (FIMC-IS), S-Pen.

Additional device-specific helper repositories are kept private.

## Other repositories

| Repository | Description |
| --- | --- |
| **[x-minecraft-launcher](https://github.com/Robtisqm/x-minecraft-launcher)** | Fork of XMCL — open-source Minecraft launcher with a modern UX (TypeScript) |
| **[YandexMusicBetaMod](https://github.com/Robtisqm/YandexMusicBetaMod)** | Yandex Music mod without Plus (fork) |

---

<p align="center">
  <sub>Exynos 4412 · mainline Linux · postmarketOS · Arch Linux ARM</sub>
</p>
