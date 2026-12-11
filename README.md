# Mirowin Sync

Sync an Obsidian vault across desktop and mobile devices through [Mirowin Sync](https://obsidian.mirowin.ru.net). The service offers end-to-end encrypted synchronization and optional web publishing for selected notes and folders.

## Set up synchronization

1. Install Mirowin Sync in Obsidian 1.13.0 or later. To install manually, download the ZIP from [GitHub Releases](https://github.com/mirowin/mirowin.obsidian.sync/releases), extract it into `.obsidian/plugins/` inside your vault, and enable the plugin under **Community plugins**. If your vault uses a different configuration folder, use its `plugins` directory.
2. Create an account and confirm your email address in the [Mirowin Sync account portal](https://obsidian.mirowin.ru.net).
3. Create a synchronization channel for your vault. Open the channel, select **Показать ID канала** (Show channel ID), and copy the ID.
4. In the Mirowin Sync settings on each device, paste the channel ID and select **Подключить** (Connect).
5. Approve the pending request under **Устройства** (Devices) in the account portal. Synchronization starts automatically after approval. You can resend an expired request in the plugin settings.

Use the account portal to view synchronization status, revoke access, or remove devices.

## Publish selected files

1. Open **Публикация → Папки и заметки → Выбрать** in the plugin, choose what to publish, and save. Folders include their subfolders and attachments.
2. Open **Публикация → Доступ и ссылки → Управлять**. Select a file or folder and apply **Private**, **Public**, or **Secret link**. Selecting a folder applies the mode to all currently published files within it. New files start private.
3. Open or copy links from the same window. Set a publishing nickname in the account portal to use it in your sharing URLs.

## Privacy

The service address is set to `obsidian.mirowin.ru.net` in the plugin. The primary synchronized copy uses end-to-end encryption. The service receives neither the encryption key nor the plaintext file names or contents of that copy. Conflicting edits are saved as separate copies.

Web publishing sends a separate, readable copy of the selected files to the service. The service operator can access that copy. Public files are open to everyone. Secret links grant access to anyone holding the link.

[MIT License](LICENSE)
