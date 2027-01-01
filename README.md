# Hej! 👋

I'm Martin, a Linux tinkerer from Stockholm, Sweden. Small Bash tools for Debian, often involving Dell hardware that refuses to cool itself, plus a self-hosted bookkeeping app, a maintained Docker image or two, fan control and the occasional PowerShell fix for Windows, SwiftUI apps for the iPhone and the Mac, and lately a Raspberry Pi that stands in for the car's USB drives.

## 🔧 What I build

**Self-hosting**
- [firmabok](https://github.com/mews-se/firmabok): Swedish bookkeeping for sole traders (enskild firma), self-hosted on your own network without cloud dependencies
- [avfallsanteckning](https://github.com/mews-se/avfallsanteckning): hazardous waste records for Swedish businesses under 6 kap. avfallsförordningen: deadlines in working days, PDFs, and a status that shows when the report to Naturvårdsverket is filed, self-hosted with no accounts anywhere
- [docker-observium](https://github.com/mews-se/docker-observium): unofficial Docker image for Observium CE, rebuilt weekly for amd64/arm64, mirrored to [Docker Hub](https://hub.docker.com/r/mewsse/observium)
- [observium-ce-archive](https://github.com/mews-se/observium-ce-archive): keeps every Observium CE build around, since upstream only ever publishes the latest one
- [dietpi-factory](https://github.com/mews-se/dietpi-factory): deploy preconfigured headless [DietPi](https://github.com/MichaIng/DietPi) from one wizard profile, to Proxmox VMs, Pi images, bare metal or a Debian system that is already running

**Tesla**
- [WallConnectorLog](https://github.com/mews-se/wallconnectorlog): self-hosted logger for the Tesla Wall Connector Gen 3. The charger keeps no history, so this polls its local API around the clock and derives real charge sessions, with a built-in web page and a Grafana dashboard
- [EVLog for the web](https://github.com/mews-se/evlog-web): your own TeslaMate in the browser, with the look of the EVLog app further down. The car right now, every drive and charge, statistics and maps, on a phone or a big screen. Plain Python and JavaScript without dependencies
- [teslausb-lite](https://github.com/mews-se/teslausb-lite): a Raspberry Pi as the car's USB drives. Sentry and dashcam clips go to your cloud storage with rclone once the car is home, and the light show, boombox and lock chime drives are filled from a cloud folder. One script, one service, one config file
- [TeslaCam viewer](https://github.com/mews-se/teslacam-viewer): plays TeslaCam clips in the browser with all cameras in sync and draws the telemetry the car stores in them as a dashboard: speed, pedals, steering, Autopilot state, g-force and the route. Nothing is uploaded. [teslacam.martinstockzell.se](https://teslacam.martinstockzell.se/)
- [teslamate-maintenance](https://github.com/mews-se/teslamate-maintenance): the maintenance chapter of the [TeslaMate](https://github.com/teslamate-org/teslamate) docs as one interactive menu: verified backups, guarded restores, closing or deleting drives and charges, PostgreSQL major upgrades

**Apple**
- [EVLog](https://github.com/mews-se/evlog-ios): native iPhone client for your own TeslaMate server: drives with route maps, charge curves, statistics and battery health, reading only from machines you run yourself, plus Tessie for charging costs if you add a key. [On the App Store](https://apps.apple.com/app/evlog/id6802532911)
- [WallConnectorLog for iOS](https://github.com/mews-se/wallconnectorlog-ios): the iPhone companion to the WallConnectorLog server: live charger status, the sessions it has derived and the charger's lifetime counters, with a demo mode a typed word away. Without a server it reads the Wall Connector itself. [On the App Store](https://apps.apple.com/app/wallconnectorlog/id6807546205)
- [No2 Log](https://github.com/mews-se/no2log-ios): iPhone app that logs toilet visits with one tap and shows what they add up to: every visit on a 24 hour dial, when the first of the day usually comes, how long you go between visits and a few useless facts. No account, nothing to buy and no network traffic, so the log stays on the phone. [no2log.martinstockzell.se](https://no2log.martinstockzell.se/)
- [Debris](https://github.com/mews-se/debris): Mac cleaner that finds what is left of apps you no longer have, uninstalls apps together with everything they own and clears caches and developer junk. It shows the list first and moves things to the Trash rather than deleting them. [Download](https://github.com/mews-se/debris/releases/latest) · [debris.martinstockzell.se](https://debris.martinstockzell.se/)

**Keeping Dell machines cool on Linux**
- [dellfan](https://github.com/mews-se/dellfan): fan control for Dell OptiPlex desktops, detecting what the machine supports and setting it up, with the SMM helper that turns the BIOS fan control off when the kernel driver cannot

**Debian host tooling**
- [hostctl](https://github.com/mews-se/hostctl): one command to update, inspect and manage your hosts
- [geodebtest](https://github.com/mews-se/geodebtest): autodetects your location and benchmarks your country's Debian mirrors
- [update-fastfetch](https://github.com/mews-se/update-fastfetch): keep [fastfetch](https://github.com/fastfetch-cli/fastfetch) up to date on Debian without waiting for the repos

**Windows**
- [no-new-outlook](https://github.com/mews-se/no-new-outlook): removes new Outlook and keeps it from coming back
- [TPFanCtrl2](https://github.com/mews-se/TPFanCtrl2): fan control for ThinkPads on Windows 10/11, a service engine plus a tray client, continuing the TPFanCtrl2 line

## 📈 Stats

![Followers](https://img.shields.io/github/followers/mews-se?logo=github&label=followers)
![Stars](https://img.shields.io/github/stars/mews-se?affiliations=OWNER&logo=github&label=stars)

![Metrics](github-metrics.svg)

---

💚 Proud sponsor of open-source projects I rely on.
