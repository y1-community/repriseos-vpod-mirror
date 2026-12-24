# RepriseOS on the Innioasis Y2 with the vPod iPod Classic emulator

RepriseOS is iPod classic firmware. vPod, the iPod Classic emulator, runs it on the Innioasis Y2 on top of Iridium, the Linux distribution forked from Y2Linux.

**RepriseOS preview release is available for the Innioasis Y2 in Innioasis Updater CE. Preview development build. Not a finished public release.**

- Small site: https://y1-community.github.io/repriseos-vpod/
- Preview release and `rom_y2.zip`: https://github.com/y1-community/repriseos-vpod/releases/tag/0.5.5
- SHA-256 of `rom_y2.zip`: `b7dff8f34d6c7504c79d3e68e81f3755da9b64f545ca81ab38596f7f149325e8`
- Main project, documentation and progress: https://ryan-specter.github.io/y2linux-vpod/
- How to get it and all preview builds: https://ryan-specter.github.io/y2linux-vpod/get/#preview
- For developers: https://ryan-specter.github.io/y2linux-vpod/developers/
- Extension repository, Linux payloads and Update Extensions: https://github.com/ryan-specter/y2linux-vpod/blob/main/docs/EXTENSIONS.md
- How it was made: https://ryan-specter.github.io/y2linux-vpod/how-it-was-built/

## Get it in Innioasis Updater

**This is iPod classic firmware.** RepriseOS is made for iPod classic hardware. vPod is the iPod Classic emulator that runs it on your Innioasis Y2, on top of Iridium, the Linux distribution forked from Y2Linux.

1. Connect your Y2 to your computer and open Innioasis Updater CE.
2. Choose RepriseOS in the firmware list for Y2.
3. Click Install and leave the cable alone until the player finishes.
4. Put the microSD card in if it is out, then follow the first-start questions. Select is Choose a Network. Menu is Don't connect. If it offers newer software, Menu is Use this version. A failed download offers Try Again.

**RepriseOS and Rockbox preview releases are available for the Y2 in Innioasis Updater CE now.** Preview builds for PodBox, RockPod, iPod classic and Iridium Full are on GitHub; more firmwares will land in Updater CE in the future.

**Flash first. Then the card.** Installing RepriseOS writes the player and leaves the card as it is. A new card is wiped and repartitioned for vPod on the first start. Back up your music and files first. To run the questions again later, open Iridium Settings, Reset, Set up again. That keeps the music.

## The Quick Menu on every firmware

**Bluetooth, Wi-Fi and Audio Output settings are always close.** Hold **Menu/Back** and **Select/OK** together at any time, on any screen, on any firmware: iPod classic, RepriseOS, Rockbox, PodBox or RockPod. The Quick Menu opens over what you are doing. Turn the wheel to Bluetooth, Wi-Fi or Audio Output, press Select/OK to open it, then press Menu/Back to close the menu and go back. Your music keeps playing.

**Power and Hold.** The Y2 has no separate Hold switch. A short press of **Power** turns Hold on or off on a lit screen. While Hold is on, the wheel, buttons and Quick Menu are ignored, but music keeps playing. Press Power again to unlock. On a dark screen, Power only wakes the screen; if Hold was on, press Power again to unlock. Hold Power for about 10 seconds to restart the Y2.
## Video

**Video playback is fixed in the 24 December preview build.** H.264 movies play with sound, pause and resume, and replay from the start. While a film plays, press Select/OK to open the scrubber: turn the wheel to move the playhead, then press Select/OK to jump there. This was checked on the Y2 with the rebuilt package. Holding Next or Previous on a film still leaves a green picture after you let go; that fix is still to come. See [What works tonight](https://ryan-specter.github.io/y2linux-vpod/progress/).

## What is inside

- RepriseOS 0.5.5 for iPod classic hardware, run by vPod on the Y2.
- The vPod extensions: Wi-Fi, Bluetooth, YouTube Music, Credits and Get More.
- The osos 2.0.5 base firmware.
- Fixed H.264 video playback and scrubber seeking, confirmed on the Y2.

## Build this zip yourself

The zip is built from the main [vPod Linux tree](https://github.com/ryan-specter/y2linux-vpod). Every flavour uses the same host tools, runner, extensions and addons; only the curated firmware and the inputs below change.

**Dependencies.** A Linux machine (or Docker, or Colima on macOS), Python 3.11 or later, `git`, `curl`, `unzip`, GNU `make`, the ARM cross compiler (`arm-linux-gnueabihf-gcc`, `arm-linux-gnueabihf-objcopy`, `arm-linux-gnueabihf-nm`), and e2fsprogs (`debugfs`, `e2fsck`, `mke2fs`). About 4 GB of free disk space is enough for one flavour. Firmware images and large inputs stay outside git.

```sh
git clone https://github.com/ryan-specter/y2linux-vpod.git
cd y2linux-vpod
# Y2Linux 1.0 Beta 9.3.71, radio firmware, Rockbox/PodBox/RockPod and Classic inputs
tools/fetch-first-install-inputs baseline-324
# ARM binaries, host tools, RVX extensions and Rockbox plugin builds (Linux with the cross compiler)
CROSS=arm-linux-gnueabihf- tools/build-poc.sh
tools/build-rvx --sdk firmware/.cache/rvx-sdk/repriseos-rvx-sdk-2.21.0 \
  firmware/rvx/extension-manager
make -C firmware/rockbox-plugins rocks
# Pack our own extensions, Linux payloads and Rockbox add-ons into repriseOS-extensions/packages/
python3 tools/pack-own-extensions
# Build this flavour (output: firmware/out/<Package>-1.0.0-beta.9.3.71-r1-first-flash.zip)
python3 firmware/make-flash-package.py --experience vpod-reprise \
  --release firmware/.cache/ci-inputs/y2linux/Y2Linux-1.0.0-beta.9.3.71-first-install \
  --radio-firmware firmware/.cache/ci-inputs/radiofw \
  --classic-reprise firmware/guest/classic-2.0.5/reprise.bin --classic-osos firmware/guest/classic-2.0.5/osos.bin --classic-rvx firmware/guest/classic-2.0.5/extensions \
  --no-owner-key --out firmware/out
```

Rename the built `<package>.zip` to `rom_y2.zip` when publishing it as a GitHub release asset for Innioasis Updater CE. The package folder also contains `MT6582_Android_scatter.txt` for SP Flash Tool (use **Download Only**) and `flash-mtkclient.py` for `mtkclient`.

The builder reads every firmware payload from the tree or the fetched inputs: the Classic 2.0.5 OS and firmware partition, the RepriseOS body and its RVX extensions, the Rockbox family zips, the reviewed radio firmware and the pinned Y2Linux release. It also stages `repriseOS-extensions/packages/` into `/data/podium/own-extensions/`, so every zip carries our own extension catalog, Linux payloads and Rockbox add-ons offline. `--classic-fw` defaults to the file `tools/fetch-classic-firmware` verifies. To bundle a different Classic firmware, use `firmware/iridium-build.py` or `firmware/make-flash-package.py` with `--osos` and `--firmware` (and `--identity`); the full options are in `docs/EXPERIENCES.md`, `docs/CLASSIC-REPRISE.md`, `docs/EXTENSIONS.md` and `docs/PREVIEW.md`.

## Contribute and keep flavours aligned

- Make generic improvements upstream in [ryan-specter/y2linux-vpod](https://github.com/ryan-specter/y2linux-vpod). Do not fork the runner, host tools or shared extensions inside a flavour repository.
- Firmware-specific behaviour belongs in that firmware project, or in an ordinary extension/addon using the documented Linux bridge (`docs/IRIDIUM-REPRISE-BRIDGE.md` for RepriseOS, the Rockbox plugin API for Rockbox forks). The host does not patch a firmware's core.
- Keep all bundled extensions and addons at the same latest revision in every flavour. A fix for one firmware must be checked against the others before release.
- Official RepriseOS extensions come from the same catalog the RepriseOS Installer desktop app reads (`https://raw.githubusercontent.com/RepriseOS/extensions/catalog/catalog-v2.json`). Homebrew apps and games come from the same homebrew catalog the desktop app reads (`https://raw.githubusercontent.com/RepriseOS/homebrew/catalog/catalog-v1.json`). Our own extensions are packaged in `repriseOS-extensions/packages/` in this tree (primary) and the `y1-community/y2linux-vpod` mirror; they are not in either official catalog.
- An extension release may carry a Linux payload (a rootfs tar.gz) for programs, scripts and dependencies. It self-stages with the extension, restores after a rootfs update and backs up replaced files. Rockbox add-ons are staged into each `.rockbox` profile that has a plugin loader (native plugins when the build's plugin ABI matches Rockbox 4.0, otherwise generated hypercall plugins). PodBox 26.12.19 has no plugin loader, so its host menu is reachable with Menu/Back + Select/OK only. The Bluetooth and Wi-Fi add-ons are a work in progress; Bluetooth, Wi-Fi and Audio Output settings are always in the Quick Menu on every firmware.
- Get More > Update Extensions (RepriseOS), Iridium Get More and the Quick Menu update every installed extension, Linux payload and Rockbox add-on. The backend is `iridium-install --update-all` (bridge op 40 and runner op 40).
- Click-wheel game zips download from `games/clickwheel-games` in [ryan-specter/y2linux-vpod](https://github.com/ryan-specter/y2linux-vpod), with [y1-community/y2linux-vpod](https://github.com/y1-community/y2linux-vpod) as the fallback.
- Report issues and open pull requests in the main project; a flavour repo only carries its release asset, site and this README. Full extension, payload, Rockbox add-on and release docs are in `docs/EXTENSIONS.md`, `docs/EXPERIENCES.md` and `docs/PREVIEW.md` in the main tree, and on the [developer page](https://ryan-specter.github.io/y2linux-vpod/developers/).


## Status

Preview package. Not every real-world row has been re-tested on this exact build. The project website and the release notes say what is verified and what is not.

RepriseOS is made by its maintainers at <a href="https://repriseos.com">repriseos.com</a> and is not an official RepriseOS release.

Built by [Ryan Specter](https://ko-fi.com/teamslide) with agentic development tools Claude, Antigravity, Freebuff and Grok Build.
