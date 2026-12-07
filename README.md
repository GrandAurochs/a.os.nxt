# Aurochs OS

Aurochs OS, styled a.OS, is a desktop operating system built as a containerized, immutable, atomic image on Fedora 45. The system updates as one unit and rolls back as one unit. It is in daily use on its maintainer's machines.

The base image in this repository is the first stage of a longer project: a desktop environment (Pasture) and application suite (a.Suite) designed around a shared data graph, replacing the current Plasma desktop piece by piece. The full picture is in [VISION.md](VISION.md), and the order of work is in [ROADMAP.md](ROADMAP.md).

## Images

Two images are built daily and signed with cosign:

| Image | For |
|---|---|
| `ghcr.io/grandaurochs/a.os.nxt-main:latest` | Standard hardware |
| `ghcr.io/grandaurochs/a.os.nxt-nvidia:latest` | NVIDIA hardware |

## Installing

a.OS installs by rebasing an existing Fedora Atomic system (such as Fedora Kinoite) onto the image:

```bash
sudo bootc switch ghcr.io/grandaurochs/a.os.nxt-main:latest
sudo systemctl reboot
```

Use the `-nvidia` image instead on NVIDIA hardware. To go back, `bootc rollback` returns to the previous deployment, and switching back to your old image works the same way.

There is no installer ISO yet. That comes when the desktop is ready for people other than its maintainer.

## What is inside

- KDE Plasma (Wayland) with Plasma Login Manager, as the current desktop while Pasture is built
- Fingerprint, U2F security key, and smartcard login support
- Tailscale, KDE Connect, and Cockpit for remote access and administration
- Steam with the usual gaming support packages
- Waterfox (from the companion [a.fox](https://github.com/GrandAurochs/a.fox) repository), Helium, and VSCodium
- A curated Flatpak set installed on first boot, including Bazaar, LibreOffice, and Okular
- A custom look-and-feel and the Fontainebleau wallpaper

## Where this is going

- **Pasture**, a Rust desktop environment on Smithay and Slint, arriving first as a panel and launcher on KWin, then as its own compositor
- **ss.Graph** and **ss.Vault**, a shared graph store and encryption boundary for application data
- **a.Suite**, graph-native applications starting with a.Password, a.Files, a.Documents, and a.Mail
- **ss.Sync**, encrypted delta sync between devices with a self-hostable, Apache-2.0 server

See [VISION.md](VISION.md) for the reasoning and [ROADMAP.md](ROADMAP.md) for the phases.

## Building

Images build in GitHub Actions from the `Containerfile` and `build_files/build.sh` in this repository, using Universal Blue's base images. The workflow runs daily and on push.

## Status

a.OS is a long-term personal project under active development. The base image is stable enough for daily use by its maintainer. Everything above the base (Pasture, the ss.* subsystems, a.Suite) is designed and in progress, not released. Expect the image to change as the desktop takes shape.

## License

The contents of this repository are licensed under the Apache License 2.0. See [LICENSE](LICENSE). Components of the future desktop carry their own licenses as described in the roadmap: Pasture and a.Suite binaries are GPLv3, libraries and the sync server are permissively licensed.
