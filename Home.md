<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🎖️ Title Keeper Wiki</span></h1><p><span>Welcome to the official documentation for </span><strong><span>Title Keeper</span></strong><span>, a Minecraft Paper server plugin for giving players more control over their in-game identity.</span></p><p><span>Title Keeper provides automatic titles, badge titles, custom titles, colour selection, and hexadecimal colour support. Badge icons are delivered through a server resource pack.</span></p><blockquote><p><strong><span>Current release:</span></strong><span> </span><a href="https://github.com/honor9i4g/title-Keeper/releases/latest"><span>TitleKeeper 1.7.0</span></a></p></blockquote><h2><span>What can Title Keeper do?</span></h2>
Feature | What it does
-- | --
🎖️ Automatic titles | Provides built-in automatic title functionality.
🏅 Badge titles | Lets players display badge-based titles.
✏️ Custom titles | Supports personalised custom titles.
🎨 Colour selection | Includes built-in title colour selection.
🌈 Hex colours | Supports hexadecimal colours for more precise title styling.
📦 Badge resource pack | Supplies the visual badge assets used by badge titles.

<h2><span>Getting started</span></h2><ol start="1"><li><p><span>Download the latest Title Keeper release from the </span><a href="https://github.com/honor9i4g/title-Keeper/releases"><span>Releases page</span></a><span>.</span></p></li><li><p><span>Put the plugin JAR in your server’s </span><code><span>plugins</span></code><span> folder.</span></p></li><li><p><span>Start or restart the Paper server.</span></p></li><li><p><span>If you want badge icons to appear, set up the included resource pack — see [<span>[Resource Pack Setup]</span>].</span></p></li><li><p><span>Test titles and badges with a player account.</span></p></li></ol><p><span>For the complete setup guide, see [<span>[Installation]</span>].</span></p><h2><span>Important: badges need the resource pack</span></h2><p><span>Badge titles need the Title Keeper resource pack to display their icons correctly.</span></p><p><span>The plugin only adds badges when:</span></p><ul><li><p><span>The badge resource-pack ZIP is available to the server.</span></p></li><li><p><code><span>resource-pack.url</span></code><span> is set in </span><code><span>plugins/TitleKeeper/config.yml</span></code><span>.</span></p></li><li><p><span>The player has successfully loaded the server resource pack.</span></p></li></ul><p><span>If the pack is missing or a player has not loaded it, the player’s title can still appear, but the badge icon is omitted and the player is notified.</span></p><p><span>See [<span>[Resource Pack Setup]</span>] for the full guide.</span></p><h2><span>Choose a topic</span></h2><ul><li><p><span>[<span>[Installation]</span>] — Install or update Title Keeper safely.</span></p></li><li><p><span>[<span>[Titles]</span>] — Understand automatic, custom, and coloured titles.</span></p></li><li><p><span>[<span>[Badges]</span>] — Learn how badge titles work.</span></p></li><li><p><span>[<span>[Resource Pack Setup]</span>] — Build, host, and configure the badge resource pack.</span></p></li><li><p><span>[<span>[Configuration]</span>] — Documented configuration options and examples.</span></p></li><li><p><span>[<span>[Troubleshooting]</span>] — Fix common plugin and badge-display problems.</span></p></li><li><p><span>[<span>[FAQ]</span>] — Quick answers for players and server owners.</span></p></li><li><p><span>[<span>[Changelog]</span>] — Notable changes by release.</span></p></li></ul><h2><span>For players</span></h2><p><span>Title Keeper is designed to make a player’s in-game identity more personal. Depending on what the server enables, players may use automatic titles, custom titles, badges, and colour choices.</span></p><p><span>If a badge is not visible, make sure the server resource pack has been accepted and finished loading. See [<span>[Troubleshooting]</span>].</span></p><h2><span>For server owners</span></h2><p><span>Keep Title Keeper updated by using the latest release and checking its release notes before upgrading. The project’s badge collection expanded to 100 badges in version 1.5.0, and version 1.7.0 added server-side resource-pack checks and per-player load tracking.</span></p><p><span>For bug reports and feature ideas, please use the </span><a href="https://github.com/honor9i4g/title-Keeper/issues"><span>GitHub Issues page</span></a><span>.</span></p><h2><span>Project links</span></h2><ul><li><p><a href="https://github.com/honor9i4g/title-Keeper"><span>Source code</span></a></p></li><li><p><a href="https://github.com/honor9i4g/title-Keeper/releases"><span>Downloads and releases</span></a></p></li><li><p><a href="https://github.com/honor9i4g/title-Keeper/issues"><span>Report an issue</span></a></p></li><li><p><a href="https://github.com/honor9i4g/title-Keeper/blob/main/LICENSE"><span>License: GPL-3.0</span></a></p></li></ul><div><hr></div><p><span>Thank you for using </span><strong><span>Title Keeper</span></strong><span>! 🎉</span></p></body></html><!--EndFragment-->
</body>
</html># 🎖️ Title Keeper Wiki

Welcome to the official documentation for **Title Keeper**, a Minecraft Paper server plugin for giving players more control over their in-game identity.

Title Keeper provides automatic titles, badge titles, custom titles, colour selection, and hexadecimal colour support. Badge icons are delivered through a server resource pack.

> **Current release:** [[TitleKeeper 1.7.0](https://github.com/honor9i4g/title-Keeper/releases/latest)](https://github.com/honor9i4g/title-Keeper/releases/latest)

## What can Title Keeper do?

| Feature | What it does |
| --- | --- |
| 🎖️ Automatic titles | Provides built-in automatic title functionality. |
| 🏅 Badge titles | Lets players display badge-based titles. |
| ✏️ Custom titles | Supports personalised custom titles. |
| 🎨 Colour selection | Includes built-in title colour selection. |
| 🌈 Hex colours | Supports hexadecimal colours for more precise title styling. |
| 📦 Badge resource pack | Supplies the visual badge assets used by badge titles. |

## Getting started

1. Download the latest Title Keeper release from the [[Releases page](https://github.com/honor9i4g/title-Keeper/releases)](https://github.com/honor9i4g/title-Keeper/releases).
2. Put the plugin JAR in your server’s `plugins` folder.
3. Start or restart the Paper server.
4. If you want badge icons to appear, set up the included resource pack — see [[Resource Pack Setup]].
5. Test titles and badges with a player account.

For the complete setup guide, see [[Installation]].

## Important: badges need the resource pack

Badge titles need the Title Keeper resource pack to display their icons correctly.

The plugin only adds badges when:

- The badge resource-pack ZIP is available to the server.
- `resource-pack.url` is set in `plugins/TitleKeeper/config.yml`.
- The player has successfully loaded the server resource pack.

If the pack is missing or a player has not loaded it, the player’s title can still appear, but the badge icon is omitted and the player is notified.

See [[Resource Pack Setup]] for the full guide.

## Choose a topic

- Installation — Install or update Title Keeper safely.
- Titles — Understand automatic, custom, and coloured titles.
- Badges — Learn how badge titles work.
- Resource Pack Setup — Build, host, and configure the badge resource pack.
- Configuration — Documented configuration options and examples.
- [Troubleshooting](https://github.com/honor9i4g/title-Keeper-resource-pack/issues/new/choose) — Fix common plugin and badge-display problems.
- [[FAQ]] — Quick answers for players and server owners.
- [[Changelog]] — Notable changes by release.

## For players

Title Keeper is designed to make a player’s in-game identity more personal. Depending on what the server enables, players may use automatic titles, custom titles, badges, and colour choices.

If a badge is not visible, make sure the server resource pack has been accepted and finished loading. See [[Troubleshooting]].

## For server owners

Keep Title Keeper updated by using the latest release and checking its release notes before upgrading. The project’s badge collection expanded to 100 badges in version 1.5.0, and version 1.7.0 added server-side resource-pack checks and per-player load tracking.

For bug reports and feature ideas, please use the [[GitHub Issues page](https://github.com/honor9i4g/title-Keeper/issues)](https://github.com/honor9i4g/title-Keeper/issues).

## Project links

- [[Source code](https://github.com/honor9i4g/title-Keeper)](https://github.com/honor9i4g/title-Keeper)
- [[Downloads and releases](https://github.com/honor9i4g/title-Keeper/releases)](https://github.com/honor9i4g/title-Keeper/releases)
- [[Report an issue](https://github.com/honor9i4g/title-Keeper/issues)](https://github.com/honor9i4g/title-Keeper/issues)
- [[License: GPL-3.0](https://github.com/honor9i4g/title-Keeper/blob/main/LICENSE)](https://github.com/honor9i4g/title-Keeper/blob/main/LICENSE)

---

Thank you for using **Title Keeper**! 🎉