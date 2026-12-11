# Mirowin Sync

Synchronize an Obsidian vault between devices through a self-hosted server. The plugin also supports optional web publishing of selected notes and folders.

## Features

- Automatic synchronization of notes and attachments with end-to-end encryption (AES-256-GCM).
- Conflict copies preserve competing file edits.
- Account management, synchronization channels, individual device credentials and synchronization status.
- Optional web publishing with a collapsible folder tree for selecting notes and folders. New web copies are private by default.
- Bulk visibility changes and shareable links in the plugin with server 0.8.2 or later.

## Requirements and setup

Requires Obsidian 1.13.0 or later and a compatible Mirowin Sync server. The plugin supports desktop and mobile devices.

1. Install Mirowin Sync from the Community plugins directory, once available, or download the matching release assets from [GitHub Releases](https://github.com/mirowin/mirowin.obsidian.sync/releases).
2. For manual installation, place `main.js`, `manifest.json` and `styles.css` in the `plugins/mirowin-sync` directory inside your vault's configuration folder (normally `.obsidian`), then enable the plugin.
3. Open your server's web account portal, register, confirm your email address, and create a synchronization channel.
4. In the plugin settings enter the server URL and channel ID, then select **Connect**. Approve the pending request in the channel’s **Devices** section. Repeat for each device.

New devices start syncing automatically after approval. Requests expire after 24 hours. Use the plugin to resend an expired or rejected request. New connections require server version 0.8.0 or later.

Channel owners can reveal and copy the connection ID in the portal. For a channel created before 0.8.1, import the existing ID from a configured plugin or backup once. The portal stores an encrypted copy and decrypts it in the browser using a key derived from the account password. Owners can revoke access or remove a device from the list. Disconnecting in plugin 0.8.1 marks the device as disconnected in the portal.

Set a unique publishing nickname in the portal to use it in new viewer and sharing URLs. Nicknames contain 3–40 lowercase Latin letters, digits, or interior hyphens. Existing technical viewer URLs remain valid. Changing the nickname retires its old URLs and reserves the old nickname.

A compatible server must be provisioned separately. This repository distributes the plugin only, not the server source or server archive. The plugin itself does not require a separate purchase.

## Privacy and network access

The plugin connects to the server URL you configure. Synchronization sends encrypted vault data; the server does not receive the vault encryption key or plaintext file names and contents of the primary synchronized copy. Account email verification is handled by the configured server.

Optional web publishing is different from encrypted synchronization: explicitly selected notes, folders and their associated files are sent to the server as a separate plaintext web copy. Manage visibility from the plugin or the account portal. Anyone can open public items. Secret-link items are accessible to people who have the link. The server operator can access this web copy even when its visibility is private.

No advertising, analytics or telemetry is implemented in the plugin. The server operator is responsible for availability, backups and network security. Use an HTTPS server URL.

## Migration from Simple Encrypted Sync

Disable the old plugin and close Obsidian. Copy its `data.json` from the old plugin directory `simple-encrypted-sync` to `mirowin-sync` before first launch to preserve existing settings. Existing approved devices keep their access. After claiming an unmanaged channel in the portal, send and approve a request from each device. Back up your vault before migration.

## Releases and license

This public repository contains plugin metadata and built release assets. Source code and builds are maintained separately in a private repository; the Obsidian Community directory can review the source through its authorized GitHub App.

[MIT License](LICENSE).
