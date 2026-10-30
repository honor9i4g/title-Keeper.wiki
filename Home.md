# TitleKeeper Wiki

Welcome to the documentation for **TitleKeeper**, a Paper server plugin for managing player titles and badge icons.

> **Current release:** [TitleKeeper 1.8.0](https://github.com/honor9i4g/title-Keeper/releases/latest)

## Features

| Feature | Description |
| --- | --- |
| Automatic titles | Displays a player's configured title based on their title permissions. |
| Custom titles | Configure title names, permission nodes, colours, badges, descriptions, durations, and optional block triggers. |
| Badge titles | Adds badge icons when the badge resource pack is available and loaded by the player. |
| Admin GUI | Browse, create, and grant configured titles with `/titlekeeper menu`. |
| GUI settings | Reload the title configuration from the in-game settings menu. |

## Installation

1. Download the plugin JAR from the [latest GitHub release](https://github.com/honor9i4g/title-Keeper/releases/latest).
2. Place the JAR in your server's `plugins` folder.
3. Start or restart your Paper server.
4. Configure titles in `plugins/TitleKeeper/custom-titles.yml`.
5. To use badge icons, follow [Badge resource pack setup](#badge-resource-pack-setup).

## Using the admin GUI

Players with the `titlekeeper.admin` permission can open the GUI with:

```text
/titlekeeper menu
```

The GUI lets admins browse configured titles, create titles, grant titles to online players, and reload the title configuration. Title creation supports a title name, permission node, duration, badge, hex colour, hover description, and optional block trigger.

## Badge resource pack setup

Badge icons require both a server-side resource-pack ZIP and a publicly accessible HTTP(S) URL.

1. Build the pack from the project with `gradlew resourcePackZip`.
2. Copy `build/libs/TitleKeeper-Badges-1.4.zip` into `plugins/TitleKeeper/`.
3. Host the ZIP at a public HTTP(S) URL.
4. Set `resource-pack.url` in `plugins/TitleKeeper/config.yml` to that URL.
5. Restart the server and accept/load the resource pack in the client.

Title text can still display if the pack is unavailable or not loaded, but the badge icon is omitted and the player is notified.

## Configuration

Custom titles are defined under `titles:` in `plugins/TitleKeeper/custom-titles.yml`. Each title can include a permission node, displayed title, badge character, hex colour, duration, description, and optional block-trigger settings. See the [example configuration](https://github.com/honor9i4g/title-Keeper/blob/main/src/main/resources/custom-titles.yml).

To reload the configuration, use `/titlekeeper reload` or select **Settings** in the admin GUI.

## Troubleshooting

- **The GUI will not open:** Check that the player has `titlekeeper.admin` and use `/titlekeeper menu`.
- **A title or badge does not appear:** Confirm the title is configured correctly and that the player has its permission node.
- **Badge icons are missing:** Verify the ZIP is in the plugin folder, `resource-pack.url` is a valid public URL, and the player successfully loaded the pack.

For help, visit [GitHub Issues](https://github.com/honor9i4g/title-Keeper/issues).

## Project links

- [Source code](https://github.com/honor9i4g/title-Keeper)
- [Releases](https://github.com/honor9i4g/title-Keeper/releases)
- [Report an issue](https://github.com/honor9i4g/title-Keeper/issues)
- [License](https://github.com/honor9i4g/title-Keeper/blob/main/LICENSE)
