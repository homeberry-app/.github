<p align="center">
  <a href="https://homeberry.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homeberry-app/.github/main/assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/homeberry-app/.github/main/assets/banner-light.svg">
      <img alt="Homeberry — Life, a little more together." src="https://raw.githubusercontent.com/homeberry-app/.github/main/assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://homeberry.app"><strong>Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://homeberry.app/how-it-works"><strong>How It Works</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://homeberry.app/family-map"><strong>Family Map</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://homeberry.app/support/hub"><strong>Hub Setup Guide</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://homeberry.app/privacy"><strong>Privacy</strong></a>
</p>

---

**Homeberry** is an offline-first, end-to-end encrypted household workspace built natively for **iPhone, iPad, and Mac** with Swift and Rust. Plan the weekend, share grocery lists, organize home projects, and coordinate Family Map — without subscriptions, cloud lock-in, or required accounts.

We open-source the entire sync, self-hosted Hub, and blind relay stack so any family or security researcher can inspect, audit, and self-host every server component that ever touches encrypted household traffic.

## Open-Source Ecosystem

| Repository | What it does |
| :--- | :--- |
| [**`homeberry-hub`**](https://github.com/homeberry-app/homeberry-hub) | Self-hosted, single-binary household Hub in Rust — encrypted recovery backups, live presence, Family Map delivery, an embedded LAN &amp; in-app PWA dashboard, and 1-click SHA-256 OTA updates. |
| [**`homeberry-relay`**](https://github.com/homeberry-app/homeberry-relay) | Stateless, zero-knowledge blind TLS 1.3 tunnel (`PRLY0001`) enabling one-click away-from-home Hub access with no VPN, dynamic DNS, or port forwarding. |
| [**`homeberry-sync`**](https://github.com/homeberry-app/homeberry-sync) | End-to-end encrypted, local-first CRDT collaboration and zero-knowledge sync protocol in Rust powering Homeberry. |
| [**`homeberry-hub-releases`**](https://github.com/homeberry-app/homeberry-hub-releases) | Official checksum-verified prebuilt binaries, macOS Menu Bar `.dmg`, Debian/Raspberry Pi `.deb`, and SHA-256 update manifests. |
| [**`homeberry-feedback`**](https://github.com/homeberry-app/homeberry-feedback) | Privacy-preserving Apple App Attest feedback intake service for optional in-app bug reports. |

## Core Architecture Principles

- **Offline-first by default:** Pages, checklists, recipes, tables, and search run locally on SQLite and Rust — even in airplane mode.
- **End-to-end encrypted before leaving your device:** Shared spaces, recovery backups (`.prismbackup`), live presence, and Family Map pins are encrypted on-device with keys that never leave your family's devices.
- **Zero-knowledge transport:** Both `homeberry-hub` and `homeberry-relay` handle only opaque ciphertext and pinned TLS 1.3 connections — they cannot read pages, locations, or dashboard passwords.
- **No account required:** Start locally, share over nearby Wi-Fi, enable optional encrypted iCloud sync, self-host your own Hub on a Mac mini or Raspberry Pi, or pair optional zero-knowledge Homeberry Cloud Hub.

## Quick Start: Self-Host Homeberry Hub

No Docker required — install a single self-contained native executable with an embedded dashboard:

```sh
# macOS
curl -fsSL https://github.com/homeberry-app/homeberry-hub/releases/latest/download/install.sh | sh

# Linux / Raspberry Pi
curl -fsSL https://github.com/homeberry-app/homeberry-hub/releases/latest/download/install.sh | sudo sh
```

```powershell
# Windows (PowerShell)
irm https://github.com/homeberry-app/homeberry-hub/releases/latest/download/install.ps1 | iex
```

Prefer containers?

```sh
docker run -d --name homeberry-hub \
  -p 127.0.0.1:8787:8787 -p 8789:8789 \
  -v homeberry-hub-data:/data \
  ghcr.io/homeberry-app/homeberry-hub:latest
```

Once running, pair your iPhone, iPad, or Mac from **Settings &rarr; Homeberry Hubs** and open the built-in Hub Dashboard directly inside Homeberry or at `http://127.0.0.1:8787`. See the full [Hub Setup Guide](https://homeberry.app/support/hub) for one-click Away-from-Home Access and self-hosting your own relay.

---

<p align="center">
  <sub>Made for real households at <a href="https://homeberry.app">homeberry.app</a>.</sub>
</p>
