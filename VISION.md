# Aurochs OS

Aurochs OS, styled a.OS, is a desktop operating system built on a containerized, immutable, atomic base. The system image updates as one unit and rolls back as one unit. That part already works. The long-term project is what runs on top of it: a desktop environment and application suite designed as one system, where applications share data through a common graph instead of passing files and payloads around.

This document describes where a.OS is going. For what exists today and what comes next, see [ROADMAP.md](ROADMAP.md).

## The base

a.OS builds on Fedora through Universal Blue's tooling, with images for standard and NVIDIA hardware. The current desktop is KDE Plasma, layered into the image with the rest of the system: biometrics and hardware-key login, Tailscale, KDE Connect, Cockpit, Steam, Waterfox, and a curated Flatpak set. Plasma is the scaffolding. It carries the system while a.OS's own desktop is built, and it leaves when that desktop can stand on its own.

## Pasture

Pasture is a.OS's own desktop environment, written in Rust on the Smithay Wayland compositor library and the Slint toolkit. It uses Material 3 design with a pasture-green identity and IBM Plex type. Pasture arrives in phases: first its panel and launcher running on KWin, then the rest of the shell, then its own compositor (ss.Comp), then Plasma leaves the image.

Pasture exists because a desktop designed around a shared data graph needs a shell that speaks the same language as the applications. Bolting that onto a desktop built for a different model would mean fighting the toolkit at every step.

## The graph at the center

Most desktops treat application data as private silos connected by files and clipboard payloads. a.OS takes a different approach: structured application data lives in one graph, and applications work with relations, not exports.

- **ss.Graph** is the storage layer for everything in the application suite that is not a user file. Documents and pictures stay files. The graph holds metadata, relations, application state, and structured records. It runs on SQLite, with a delta log that doubles as the sync and audit trail.
- **ss.Vault** is the encryption boundary. Applications ask ss.Vault to store secrets; ss.Vault encrypts them before they reach the graph. Your login password unlocks the vault. Each vault can choose how much it encrypts beyond secrets, up to everything.
- **ss.Contractor** brokers work between applications. When an app needs a capability it does not own, ss.Contractor writes a contract into the graph: who asked, who provides, what data, what scope. Standard freedesktop calls (portals, open-with, file choosers) go through ss.Contractor, so existing applications participate without knowing a.OS exists.
- **ss.Ghost** runs ephemeral application slices. When a.Mail shows a document attachment, it does not need all of a.Documents. It asks for the read capability, and a small sandboxed ghost shows just the reader. If you need more, the same contract promotes to the full application, with the same data, no re-upload.
- **ss.Sync** moves the graph between your devices as encrypted deltas, in the family of Firefox Sync, Brave Sync, and Git. Only changes travel. The sync server is self-hostable and Apache-2.0 licensed, and it only ever stores ciphertext.

Every handoff between applications is a contract in the graph, and contracts are visible. a.OS shows you a handoffs history: which app asked which app for what, under what scope, and how it ended. No other desktop offers that record. We think it should be normal.

## a.Suite

a.Suite is a.OS's own applications, built on the graph from the start. The first four are the foundation slice. The suite is planned to grow well beyond them, covering the core applications a desktop needs, each one graph-native rather than ported:

- **a.Password** manages credentials in ss.Vault-backed vaults, with the graph doing real work: password history, reuse detection, and blast-radius views that show what a compromised credential touches.
- **a.Files** manages files and provides the file picker every other app uses.
- **a.Documents** reads and annotates documents, and provides the reader ghost other apps borrow.
- **a.Mail** is the mail client whose attachment flow is the founding example of the ghost model.

## Principles

- **Your data is a graph you own.** Relations between your records are first-class, inspectable, and exportable. The canonical export is a supported format, not an afterthought.
- **Encryption is structural, not a feature.** Secrets are encrypted before storage by design, sync moves ciphertext only, and the server side is open for anyone to vet or run.
- **Handoffs are visible.** When applications pass your data between each other, the record of it belongs to you.
- **Standards at the door.** Existing applications work through standard freedesktop interfaces. a.OS adds machinery behind those interfaces instead of demanding new APIs.
- **Built in the open, shipped as its own image.** a.OS does not aim for Fedora upstream. It is one project's system, distributed as a complete image, with permissive-licensed libraries where reuse helps others.

## Status

a.OS is a long-term project under active development. The base image is in daily use. Pasture, the ss.* subsystems, and a.Suite are designed and being built in the order the roadmap describes. Nothing here is a release announcement. It is a statement of intent, kept honest by the roadmap next to it.
