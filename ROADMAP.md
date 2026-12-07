# a.OS Roadmap

This roadmap is ordered, not dated. Items move when they are done, and the order reflects dependencies: each phase makes the next one possible. For the reasoning behind the design, see [VISION.md](VISION.md).

## Now: the base image

Shipping today, in daily use:

- Fedora 45 bootc images (standard and NVIDIA) built daily with Universal Blue tooling, cosign-signed.
- KDE Plasma desktop with Plasma Login Manager, biometrics (fingerprint, U2F, smartcard), Tailscale, KDE Connect, Cockpit, Steam, Waterfox, Helium, VSCodium, curated Flatpaks.

Near-term base work:

- Replace the template README with real project documentation (VISION and this roadmap are the start).
- Verify and fix image metadata (ArtifactHub labels, logo).
- Keep the image current with Fedora releases.

## Phase 1: ss.Vault and ss.Graph core

The foundation everything else stands on.

- ss.Vault daemon: Argon2id unlock from the login password via PAM, master key with password, recovery, and optional hardware slots; per-item AEAD encryption; per-vault encryption modes (secrets-only default, encrypt-everything available).
- ss.Graph on SQLite: nodes, per-field versioned values, edges, blind indexes, delta log, FTS5. Engine-neutral adapter API with a conformance suite and canonical export.
- Secret Service provider (`org.freedesktop.secrets`) so existing applications can store secrets in ss.Vault, with KWallet import.
- **a.Password** first release: vaults, item history, reuse detection, blast-radius view.

## Phase 2: Pasture shell on KWin

Pasture's face arrives while Plasma still hosts the session.

- l.Platform: Slint platform backend on smithay-client-toolkit (layer-shell, xdg-foreign sheets, drag-and-drop, activation).
- l.Components: Material 3 components and design tokens, live-applied from ss.Graph.
- Panel and launcher as layer-shell clients replacing Plasma's.
- Notifications and quick settings.
- Sheet-ghost proof of concept: a ghost parented into a host window on KWin.

## Phase 3: contracts and files

- ss.Contractor: capability registry (verb + object, MIME routing), contract lifecycle, per-capability grants, xdg portal backend (OpenURI, Email, FileChooser, Secret, Print), visible handoffs view.
- ss.Ghost host: sandboxed transient services, scoped graph tokens, trust chrome.
- **a.Files**: file management, file metadata in ss.Graph, FileChooser picker ghost.

## Phase 4: documents and sync

- **a.Documents**: reader and annotation, document-reader ghost (the a.Mail attachment flow, before a.Mail).
- ss.Sync: delta exchange between devices, pairing (QR and word list) with optional account sign-in, recovery key, self-hostable Apache-2.0 relay server, direct transfer when devices can reach each other. Fixed 180-day delta retention with snapshot compaction.

## Phase 5: the Pasture compositor

- ss.Comp: Smithay compositor with the protocol floor Pasture needs (xdg-shell, xdg-foreign, layer-shell, session-lock, fractional scaling, explicit sync, screencopy), native ghost embedding, KWin kept as fallback during the transition.
- Session pieces: greeter, lock screen, settings app.
- Plasma leaves the image when Pasture covers the daily-driver surface.

## Phase 6: a.Mail and the suite completed

- **a.Mail**: full mail client on ss.Graph metadata and FTS5, ghost-based attachment reading, compose ghosts for other apps.
- Third-party capability providers open up once the policy model has mileage: signed manifests, sandbox review tiers.
- Engine watch: re-evaluate Minigraf at its v3.0.0 release and LadybugDB if it reaches a storage-stability commitment, as alternative ss.Graph adapters behind the conformance suite.

## Not planned

- Fedora upstream packaging. a.OS ships as its own image.
- A proprietary tier. Pasture and a.Suite binaries are GPLv3; libraries and the sync server are permissively licensed.
- Advertising, accounts you cannot self-host, or any telemetry that is not explicit and opt-in. The one planned exception is an "I've installed!" button that sends a hashed hardware identifier so each machine counts once, anonymously, with the server open and self-hostable like the sync server.
