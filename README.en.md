[Русский](./README.md) · **English**

# Forever Hub

A Windows add-on manager for **WoW Forever**. Install add-ons from the catalog, choose a version, and restore a backup if needed. You decide when to apply each update.

**Preview 0.3.0** · Windows x64 · English and Russian interface

![Forever Hub home screen in Russian](./ForeverHub.png)

## Included add-ons

| Add-on | Version | Features |
| --- | --- | --- |
| Forever Quest Tracker | 2.0.1 | Quest objectives, routes, personal notes, and party progress |
| Forever Merchant | 1.0.0 | Vendor search, favorites, recipe highlights, repairs, and buyback |

## Getting started

1. Extract the entire player ZIP and run `ForeverHub.exe`. The interface requires the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. To switch from Russian to English, open **Настройки → Основные → Язык → English**.
3. Select **Find game** or choose the `_forever_/Interface/AddOns` folder manually.
4. Close the game. Select **Versions & ZIP** on an add-on card, choose a version, and confirm the installation.

## Managing add-ons

- **Profiles** install missing add-ons from a saved set.
- **Backups** preserve the current add-on folder before replacement. You can enable WTF settings backups separately.
- **Forever Doctor** checks folder structure, dependencies, and file references. Third-party add-ons are available for read-only inspection.
- **Updates** can be filtered by release channel — Stable, Beta, or Alpha. The online catalog requires the `channel.txt` and `publisher.pub` files from the player build.

## Feedback

Open the **Issues** tab in this repository. Include your Hub and add-on versions, steps to reproduce the problem, and what you expected to happen. Hide personal information in screenshots before posting.

Forever Hub is an independent community project and is not affiliated with Blizzard Entertainment.
