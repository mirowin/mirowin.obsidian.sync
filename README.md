# Mirowin Sync

Synchronize an Obsidian vault between devices through a self-hosted server. The plugin also supports optional web publishing of selected notes and folders.

## Features

- Automatic synchronization of notes and attachments with end-to-end encryption (AES-256-GCM).
- Conflict copies preserve competing file edits.
- Account management, synchronization channels, individual device credentials and synchronization status.
- Optional web publishing with private, public or secret-link visibility. New web copies are private by default.

## Requirements and setup

Requires Obsidian 1.13.0 or later and a compatible Mirowin Sync server. The plugin supports desktop and mobile devices.

1. Install Mirowin Sync from the Community plugins directory, once available, or download the matching release assets from [GitHub Releases](https://github.com/mirowin/mirowin.obsidian.sync/releases).
2. For manual installation, place `main.js`, `manifest.json` and `styles.css` in the `plugins/mirowin-sync` directory inside your vault's configuration folder (normally `.obsidian`), then enable the plugin.
3. Open your server's web account portal, register and confirm your email address, create a synchronization channel, and issue an individual device code.
4. In the plugin settings enter your server URL, channel ID and device code, and connect. Repeat for each device using the same channel and a separate device code.

A compatible server must be provisioned separately. This repository distributes the plugin only, not the server source or server archive. The plugin itself does not require a separate purchase.

## Privacy and network access

The plugin connects to the server URL you configure. Synchronization sends encrypted vault data; the server does not receive the vault encryption key or plaintext file names and contents of the primary synchronized copy. Account email verification is handled by the configured server.

Optional web publishing is different from encrypted synchronization: explicitly selected notes, folders and their associated files are sent to the server as a separate plaintext web copy. Visibility is managed in the account portal; public items can be accessed by anyone and secret-link items by people who have the link. The server operator can access this web copy even when its visibility is private.

No advertising, analytics or telemetry is implemented in the plugin. The server operator is responsible for availability, backups and network security. Use an HTTPS server URL.

## Migration from Simple Encrypted Sync

Disable the old plugin and close Obsidian. Copy its `data.json` from the old plugin directory `simple-encrypted-sync` to `mirowin-sync` before first launch to preserve existing settings. For channels migrated to account-based access, obtain a new individual device code in the server portal. Repeat on each device. Back up your vault before migration.

## Releases and license

This public repository contains plugin metadata and built release assets. Source code and builds are maintained separately in a private repository; the Obsidian Community directory can review the source through its authorized GitHub App.

[MIT License](LICENSE).
