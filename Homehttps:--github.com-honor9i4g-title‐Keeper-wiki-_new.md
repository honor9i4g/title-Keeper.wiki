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

1. Build the pack with `gradlew resourcePackZip`.
2. Copy `build/libs/TitleKeeper-Badges-1.4.zip` into `plugins/TitleKeeper/`.
3. Start the server once. TitleKeeper creates `plugins/TitleKeeper/resource-pack-port.txt` with the default port `8080`.
4. To choose another port, replace `8080` in that file with an available port number, then restart the server.
5. Make sure players can reach the server on that port. If the plugin cannot automatically detect the address players use, set `resource-pack.host` in `plugins/TitleKeeper/config.yml` to the public hostname or IP.

No separate pack-hosting service or `resource-pack.url` setting is needed. The local ZIP is still delivered to each player's Minecraft client; badges appear after the pack loads successfully. If the pack is missing or not loaded, the title can still display without its badge icon.

## Configuration

Custom titles are defined under `titles:` in `plugins/TitleKeeper/custom-titles.yml`. Each title can include a permission node, displayed title, badge character, hex colour, duration, description, and optional block-trigger settings. See the [example configuration](https://github.com/honor9i4g/title-Keeper/blob/main/src/main/resources/custom-titles.yml).

To reload the configuration, use `/titlekeeper reload` or select **Settings** in the admin GUI.

## Troubleshooting

- **The GUI will not open:** Check that the player has `titlekeeper.admin` and use `/titlekeeper menu`.
- **A title or badge does not appear:** Confirm the title is configured correctly and that the player has its permission node.
- **Badge icons are missing:** Verify the ZIP is in the plugin folder, the configured pack port is reachable by players, and the player successfully loaded the pack.

For help, visit [GitHub Issues](https://github.com/honor9i4g/title-Keeper/issues).

## Project links

- [Source code](https://github.com/honor9i4g/title-Keeper)
- [Releases](https://github.com/honor9i4g/title-Keeper/releases)
- [Report an issue](https://github.com/honor9i4g/title-Keeper/issues)
- [License](https://github.com/honor9i4g/title-Keeper/blob/main/LICENSE)
