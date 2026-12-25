<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/filebot-banner-dark.png">
    <img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/filebot-banner.png" alt="FileBot: your mess, properly named" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/junkerderprovinz/filebot/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/filebot/build.yml?branch=main&label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/filebot/actions/workflows/lint.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/filebot/lint.yml?branch=main&label=Lint&style=for-the-badge&logo=githubactions&logoColor=white" alt="Lint" height="36"></a>&nbsp;
  <a href="https://hub.docker.com/r/junkerderprovinz/filebot"><img src="https://img.shields.io/docker/pulls/junkerderprovinz/filebot?style=for-the-badge&logo=docker&logoColor=white&label=Pulls&color=1d99f3" alt="Docker Pulls" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/filebot/pkgs/container/filebot"><img src="https://img.shields.io/badge/Arch-amd64%20%7C%20arm64-success?style=for-the-badge&logo=linux&logoColor=white" alt="Arch" height="36"></a>&nbsp;
  <a href="https://www.filebot.net/"><img src="https://img.shields.io/badge/Engine-FileBot-e8762d?style=for-the-badge&logoColor=white" alt="FileBot" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white" alt="License: AGPL-3.0" height="36"></a>
</p>

<p align="center">
<b>FileBot, in your browser.</b> Rename movies, shows and music from any device. No VNC client, no local install.<br>
This runs the full FileBot desktop app inside a single container and streams it to your browser over <a href="https://github.com/selkies-project/selkies">Selkies</a> (H.264 video), so scrolling through a season's worth of files and dragging them around feels like a local window.
</p>

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [Getting started](#5-getting-started)
6. [Your FileBot license](#6-your-filebot-license)
7. [Automatic mode](#7-automatic-mode)
8. [How AI is used here](#8-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <a href="https://ca.unraid.net/apps?q=filebot"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="Install from Unraid&#x27;s Community Applications" width="168.773" height="54.278"></a>
  <a href="https://mos-official.net/apps.html?search=FileBot"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/zimaos-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Install from the ZimaOS and CasaOS store" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/umbrel-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Install from the umbrelOS community app store" width="168.773" height="54.278"></a>
  <br>
  <a href="https://github.com/junkerderprovinz/truenas-apps#filebot"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Install on TrueNAS with a ready-made YAML file" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/filebot/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10030.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(10944.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/download-buttons/buttons.svg?v=82f17b61f294#svgView(viewBox(11858.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/screenshots/filebot-1.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/screenshots/filebot-1-light.png" alt="The Rename panel of FileBot with 17 messy movie file names on the left and their matched names with the year on the right" width="100%"></picture></p>

### Messy names in, tidy names out

FileBot looks up your movies on TheMovieDB and shows the new names next to the old ones. Nothing is renamed until you click.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/screenshots/filebot-2.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/filebot/main/.github/assets/screenshots/filebot-2-light.png" alt="The Episodes panel of FileBot with the numbered episode titles of the series One Step Beyond" width="100%"></picture></p>

### A whole series, looked up at once

Type in a show and the Episodes panel lists every season with its titles. Copy the list or save it as a file.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

- **The real program.** This is the FileBot desktop app itself, installed unmodified from FileBot's own package repository and updated with every weekly build. Rename, Episodes, Subtitles, SFV, Filter and List all work as they do on a desktop.
- **Everything FileBot needs to match well.** MediaInfo, chromaprint for AcoustID music matching, 7-Zip and unrar for archives, mkvtoolnix, AtomicParsley and ffmpeg come along, the same helpers the official FileBot images carry.
- **Dark from the first start.** FileBot opens in its Darcula theme, and the file dialogs follow. For another theme, set `net.filebot.theme` in `/config/filebot/system.properties`, or `FILEBOT_THEME` before the first start.
- **The whole tab for FileBot.** The main window fills the browser tab without a title bar of its own. Dialogs keep theirs, open at their own size, and the file dialogs begin in `/storage`, the folder you map your media to.
- **Titles in your language.** FileBot's own interface is English only, but episode and movie titles come in whatever language you pick in its language menu, German included.
- **An automatic mode if you want one.** FileBot's amc script can watch a folder and sort new movies, shows and music into your library on its own, see [Automatic mode](#5-automatic-mode).
- **Back on its own.** Close FileBot by accident and it starts again within a few seconds, without a container restart.
- **Nothing lost on updates.** Your license, settings, history and cache live under `/config/filebot`.

<br>

<p><a id="5-getting-started" href="#5-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-getting-started-dark.svg"><img src=".github/assets/sections/5-getting-started.svg" alt="5. Getting started" width="100%"></picture></a></p>

On Unraid, install **FileBot** from [Community Applications](https://ca.unraid.net/apps?q=filebot). Anywhere else, one container is enough:

```sh
docker run -d --name filebot -p 3001:3001 --shm-size=1gb \
  -e PUID=99 -e PGID=100 \
  -v /path/to/config:/config \
  -v /path/to/media:/storage \
  junkerderprovinz/filebot:latest
```

Then open `https://<server>:3001` and accept the self-signed certificate once. Your media is under `/storage` in every file dialog.

> [!NOTE]
> The WebUI has no login by default, for use on a trusted LAN. Set `CUSTOM_USER` and `PASSWORD` to turn on the built-in login, and never expose the WebUI to the internet without a VPN or an authenticating reverse proxy in front.

### Other Docker hosts

[compose.yaml](compose.yaml) runs FileBot on any Linux server with Docker. Put it in a folder of its own, point the folders under `volumes` at your files and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install FileBot from the [MOS Hub](https://mos-official.net/apps.html?search=FileBot).
- **ZimaOS and CasaOS:** add the [community store](https://github.com/junkerderprovinz/zimaos-apps#install) and install FileBot from it.
- **umbrelOS:** add the [community app store](https://github.com/junkerderprovinz/umbrel-apps#install) and install FileBot from it.

### Proxmox VE

FileBot runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, FileBot needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/filebot` on the host. Proxmox still calls this a technology preview.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install filebot
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for FileBot and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/filebot`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for FileBot and paste [compose.yaml](compose.yaml).

On its first start the container takes over the folders under `volumes`. Set `PUID` and `PGID` to your own user's IDs so the files stay yours and you can still open them over the network. `id` over SSH shows them, and the first user on a Synology is usually 1026 in group 100.

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="6-your-filebot-license" href="#6-your-filebot-license"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-your-filebot-license-dark.svg"><img src=".github/assets/sections/6-your-filebot-license.svg" alt="6. Your FileBot license" width="100%"></picture></a></p>

FileBot is commercial software by Reinhard Pointner, and renaming needs a license from [filebot.net](https://www.filebot.net/purchase.html). This image ships none. It installs FileBot as it comes, and you bring your own key, the same as on a desktop.

Pick whichever way of activating it suits you:

- **Drop it in.** Put the `license.txt` you got from FileBot into the container's `/config` folder (on Unraid, the appdata folder) and restart. The container activates it once and renames the file to `license.txt.activated`.
- **From the app.** Without a license, FileBot's Rename button offers Paste License Key and Select License File.
- **From a shell.** `docker exec -it -u abc filebot filebot --license /config/license.txt`

If you move over from another FileBot container, copy its `license.psm` into `/config/filebot/` and FileBot finds it on the next start. The settings in `prefs.properties` and the rename history in `history.xml` can come along the same way.

<br>

<p><a id="7-automatic-mode" href="#7-automatic-mode"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/7-automatic-mode-dark.svg"><img src=".github/assets/sections/7-automatic-mode.svg" alt="7. Automatic mode" width="100%"></picture></a></p>

Set `AMC_ENABLED=1` and the container runs FileBot's [amc script](https://www.filebot.net/amc.html) on a watch folder every `AMC_INTERVAL` seconds (1800 by default). New movies, shows and music are matched and sorted into the output folder, in Movies, TV Shows, Anime and Music folders. A round waits while anything in the watch folder changed within the last `AMC_INPUT_STABLE_TIME` seconds, so a download that is still running is left alone.

The watch folder is `/watch` and the output `/output`, or any path under `/storage` through `AMC_INPUT_DIR` and `AMC_OUTPUT_DIR`. `AMC_ACTION` starts at `test`, which only writes the plan into `/config/filebot/amc.log`. Read it once, then switch to `move`, `copy` or `hardlink`. amc needs your license for every action, the test run included.

The other settings carry the same names as in jlesage/filebot (`AMC_LANG`, `AMC_CONFLICT`, `AMC_MATCH_MODE`, `AMC_ARTWORK`, `AMC_SUBTITLE_LANG`, the four `AMC_*_FORMAT` and `AMC_CUSTOM_OPTIONS`), so a template moved over from there keeps working. Files already handled are listed in `/config/filebot/amc-exclude.txt` and skipped on later rounds.

<br>

<p><a id="8-how-ai-is-used-here" href="#8-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/8-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/8-how-ai-is-used-here.svg" alt="8. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas or feature requests? Please [open a GitHub issue](https://github.com/junkerderprovinz/filebot/issues). A question about FileBot itself, its formats or its license is best asked in the [FileBot forum](https://www.filebot.net/forums/).

<sub>[FileBot](https://www.filebot.net/) is commercial software by Reinhard Pointner, and this project is not affiliated with or endorsed by it. The FileBot name and logo belong to their owner and are used here only to name the application this image packages. The packaging here is AGPL-3.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE) for the bundled software.</sub>
