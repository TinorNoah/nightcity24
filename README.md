<div align="center">

<img src="screenshots/splash.png" width="920" alt="Night City 24 loading screen with slanted yellow lettering and a cyan scan line">

# Night City 24

A Cyberpunk 2077-inspired Discord theme for Equibop, Equicord and Vencord.

[![version](https://img.shields.io/badge/version-4.5.0-c5003c?style=flat-square&labelColor=000000)](https://github.com/TinorNoah/nightcity24/blob/main/nightcity24.theme.css)
[![Equibop](https://img.shields.io/badge/Equibop-55ead4?style=flat-square&labelColor=000000)](https://github.com/Equicord/Equibop)
[![Equicord](https://img.shields.io/badge/Equicord-fcee0a?style=flat-square&labelColor=000000&color=fcee0a)](https://equicord.org/)
[![Vencord](https://img.shields.io/badge/Vencord-c5003c?style=flat-square&labelColor=000000)](https://vencord.dev/)

[Install](#install) · [Preview](#preview) · [Customize](#customize) · [FAQ](#faq) · [Report a bug](#feedback)

</div>

![Night City 24 chat with a yellow channel header, cyan date divider and two search results for gate](screenshots/chat.png)

*Chat and search preview rendered with the 4.5.0 stylesheet and fictional messages.*

## Install

For automatic updates, paste this URL into **Settings → Themes → Online Themes** and enable **Night City 24**.

```text
https://raw.githubusercontent.com/TinorNoah/nightcity24/main/nightcity24.theme.css
```

> [!IMPORTANT]
> Enable only one copy. Turn off any local copy before enabling the URL. Night City 24 includes its own panel layout, terminal Home icon and private channel colors. Leave system24, Midnight and Private Channel Recolor disabled.

<details>
<summary><strong>Install a local copy for offline use or customization</strong></summary>

1. [Download the stylesheet](https://raw.githubusercontent.com/TinorNoah/nightcity24/main/nightcity24.theme.css) and save it as `nightcity24.theme.css`.
2. Put it in your client's themes folder. Equibop uses the following locations.

| OS | Path |
| --- | --- |
| macOS | `~/Library/Application Support/equibop/themes` |
| Windows | `%APPDATA%\equibop\themes` |
| Linux | `~/.config/equibop/themes` |

3. Disable the online copy. In **Themes**, choose **Load missing Themes** if needed, then enable the local copy.

Local copies stay on the version you saved. Back up your edits before replacing the file.

</details>

## Preview

### Equibop on macOS

These screenshots show version 4.5.0 on a demo account. Select an image to see it at full size.

![Friends navigation with the terminal Home icon, yellow panel labels and Active Now sidebar](screenshots/home.png)

| Voice & Video | Equicord plugins |
| --- | --- |
| [![Voice settings with cyan sliders and a yellow Mic Test button](screenshots/settings.png)](screenshots/settings.png) | [![Plugin manager with yellow counts, red card borders and cyan switches](screenshots/plugins.png)](screenshots/plugins.png) |

<table>
  <tr><th width="32%">Right-click menu</th><th width="68%">Quick Switcher</th></tr>
  <tr>
    <td><a href="screenshots/menu.png"><img src="screenshots/menu.png" alt="Settings menu with cyan keyboard focus, yellow submenu arrows and red Log Out"></a></td>
    <td><a href="screenshots/quick.png"><img src="screenshots/quick.png" alt="Quick Switcher with the search field and keyboard shortcuts"></a></td>
  </tr>
</table>

### Voice and emoji examples

The voice tiles, emoji picker and loading screen above the title are sample layouts rendered with the same stylesheet. The initials and emoji selection are fictional.

![Camera-off voice tiles with red grids and yellow arcs around two sample avatars](screenshots/voice.png)

<table>
  <tr>
    <td width="54%"><a href="screenshots/emoji.png"><img src="screenshots/emoji.png" alt="Emoji picker with a yellow active tab, red headings and a cyan selection outline"></a></td>
    <td>
      <strong>Emoji and stickers</strong>
      <p>Yellow marks the current tab and category. A cyan outline follows the selected emoji.</p>
      <strong>Voice calls</strong>
      <p>The grid sits behind camera-off avatars. Live video, screen shares, custom tile backgrounds and speaking indicators keep their own layers.</p>
      <strong>Profiles</strong>
      <p>Standard profiles use yellow handles and red section titles. Custom colors, banners and frames keep their artwork.</p>
    </td>
  </tr>
</table>

## Customize

Edit the first `:root` block in your [local stylesheet](nightcity24.theme.css). For example, set `--nc-labels` to `none` to hide the small panel labels while keeping the frames.

| Variable | Default | Controls |
| --- | --- | --- |
| `--nc-gap` | `14px` | Panel spacing. Allow at least 10px with labels enabled. |
| `--nc-labels` | `block` | Panel labels such as NAV, CHAT and INPUT |
| `--nc-font` | DM Mono with local fallbacks | Interface and code text |
| `--nc-display` | Local condensed fonts | Headings and panel labels |

### Palette

| Variable | Default | Where it appears |
| --- | --- | --- |
| `--nc-black` | `#000` | Main backgrounds |
| `--nc-yellow` | `#fcee0a` | Channel headers, active picker tabs and friend names |
| `--nc-cyan` | `#55ead4` | Keyboard focus, icons, active channels and dates |
| `--nc-red` | `#c5003c` | Unread indicators, selection and striped accents |
| `--nc-signal` | `#ff4854` | Section headings and destructive menu commands |
| `--nc-link` | `#ff537c` | Links and unread channel names |
| `--nc-line` | `#782735` | Panel and menu borders |

Some artwork uses fixed colors. The theme requests **DM Mono** from Google Fonts and **asciid** from system24. Both fonts are optional. The CSS works with local fallbacks and requires no scripts or build step.

## FAQ

**How do I know the update loaded?**

The 4.5.0 theme card reads “Night City 24 • HUD menus, popups, expression picker and search.” If an older version is showing, check for duplicate copies and allow a few minutes for GitHub's cache to refresh. Fully quit and reopen the client when convenient. If GitHub returns HTTP 429, use the local installation above.

**Why do I still see system24 at startup?**

Check that only Night City 24 is enabled. The theme changes Discord’s connection screen after the client loads the stylesheet. Equibop’s initial launch window is separate. Reduced motion keeps the scan line still.

**What if scrolling or channel switching feels slow?**

Disable duplicate themes and overlapping Quick CSS snippets. Compare the same channel with Night City enabled and disabled while keeping plugins unchanged. If the slowdown follows the theme, include the view and action in your report.

**Which clients have been tested?**

Version 4.5.0 was checked in Equibop on macOS with Equicord. Standalone Equicord and Vencord installs, Windows, Linux and BetterDiscord are unverified. Discord updates can rename individual panel styles even when the palette still works.

## Feedback

[Open a GitHub issue](https://github.com/TinorNoah/nightcity24/issues/new) or [join the Discord](https://discord.gg/ukdfjvYsKa). Include your client, operating system, Discord build, theme version and steps to reproduce the issue. Hide private messages, account details and invites in any screenshots.

Editing the stylesheet? See the [manual test checklist](docs/testing.md).

## Credits

- [TinorNoah](https://github.com/TinorNoah) maintains Night City 24.
- [refact0r’s system24](https://github.com/refact0r/system24) and [Midnight](https://github.com/refact0r/midnight-discord) inspired the panel layout, labels and ASCII loader. Night City 24 has its own stylesheet and uses system24’s asciid font.
- The private channel lock colors are adapted from [KrstlSkll69/vc-snippets](https://github.com/KrstlSkll69/vc-snippets).

[Back to top](#night-city-24)
