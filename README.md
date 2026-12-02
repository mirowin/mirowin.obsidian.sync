# Mirowin Sync

Плагин для синхронизации хранилищ Obsidian через собственный сервер со сквозным шифрованием.

В этом репозитории публикуются только [готовые релизы](https://github.com/mirowin/mirowin.obsidian.sync/releases). Исходный код и сборка находятся в отдельном приватном репозитории.

## Установка

Скачайте архив `mirowin-sync-plugin-<версия>.zip` из Releases. Поместите `main.js`, `manifest.json` и `styles.css` в `.obsidian/plugins/mirowin-sync` и включите плагин в Obsidian. Для установки сервера используйте архив `mirowin-sync-server-<версия>.zip`.

При переходе с Simple Encrypted Sync отключите старый плагин и перенесите его `data.json` из `.obsidian/plugins/simple-encrypted-sync` в `.obsidian/plugins/mirowin-sync` до первого запуска, чтобы сохранить адрес сервера и ID канала. Повторите на каждом устройстве. Серверный установщик сохраняет существующие данные и настройки порта.

Лицензия MIT.
