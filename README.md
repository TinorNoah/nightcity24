<div align="center">

<img src="screenshots/splash.png" alt="Night City 24 splash — NIGHT CITY 24, NETWATCH incoming, Wake the fuck up, samurai" width="920">

# Night City 24

**Wake the fuck up, samurai.** A Cyberpunk 2077-inspired theme for Equibop / Equicord / Vencord.

One CSS file. Paste a link or drop it in Themes. No scripts, no builds, no extra packages.

[![version](https://img.shields.io/badge/version-4.5.0-c5003c?style=flat-square&labelColor=000000)](https://github.com/TinorNoah/nightcity24/blob/main/nightcity24.theme.css)
[![Equibop](https://img.shields.io/badge/Equibop-55ead4?style=flat-square&labelColor=000000)](https://github.com/Equicord/Equibop)
[![Equicord](https://img.shields.io/badge/Equicord-fcee0a?style=flat-square&labelColor=000000&color=fcee0a)](https://equicord.org/)
[![Vencord](https://img.shields.io/badge/Vencord-c5003c?style=flat-square&labelColor=000000)](https://vencord.dev/)
[![stars](https://img.shields.io/github/stars/TinorNoah/nightcity24?style=flat-square&color=fcee0a&labelColor=000000)](https://github.com/TinorNoah/nightcity24/stargazers)
[![last commit](https://img.shields.io/github/last-commit/TinorNoah/nightcity24?style=flat-square&color=55ead4&labelColor=000000)](https://github.com/TinorNoah/nightcity24/commits/main)
[![Discord](https://img.shields.io/badge/Discord-feedback-5865F2?style=flat-square&labelColor=000000&logo=discord&logoColor=55ead4)](https://discord.gg/ukdfjvYsKa)

[Preview](#preview) · [Install](#install) · [Palette](#palette) · [Features](#whats-inside) · [Feedback](#feedback) · [FAQ](#faq) · [Credits](#credits)

</div>

> [!IMPORTANT]
> Enable **one copy** of Night City 24. When switching from the online theme to a local file, turn off the URL first. Version 4 includes its own panel styles and lock colors. Leave Midnight, system24 and Private Channel Recolor disabled.

## Install

For automatic updates from `main`, paste this URL into Settings → Themes → Online Themes, then enable **Night City 24**.

```text
https://raw.githubusercontent.com/TinorNoah/nightcity24/main/nightcity24.theme.css
```

<p align="center">
  <a href="https://raw.githubusercontent.com/TinorNoah/nightcity24/main/nightcity24.theme.css"><img src="https://img.shields.io/badge/Download-nightcity24.theme.css-fcee0a?style=for-the-badge&labelColor=000000&logo=css3&logoColor=55ead4" alt="Download nightcity24.theme.css"></a>
  <a href="https://discord.gg/ukdfjvYsKa"><img src="https://img.shields.io/badge/Discord-leave_feedback-5865F2?style=for-the-badge&labelColor=000000&logo=discord&logoColor=55ead4" alt="Leave feedback on Discord"></a>
  <a href="https://github.com/TinorNoah/nightcity24/stargazers"><img src="https://img.shields.io/badge/Star-this_repo-c5003c?style=for-the-badge&labelColor=000000" alt="Star this repo"></a>
</p>

```mermaid
%%{init: {'theme':'base','themeVariables': {'primaryColor':'#000000','primaryTextColor':'#fcee0a','primaryBorderColor':'#55ead4','lineColor':'#55ead4','secondaryColor':'#111111','tertiaryColor':'#000000','fontFamily':'monospace'}}}%%
flowchart LR
  A["Copy the URL"] --> B["Paste in Online Themes"]
  B --> C["Enable Night City 24 only"]
```

<details>
<summary><strong>Install from a local file</strong> — macOS / Windows / Linux paths</summary>

1. Download [`nightcity24.theme.css`](nightcity24.theme.css) from the branch you want to use.
2. Drop it in your themes folder:

| OS | Path |
| --- | --- |
| macOS | `~/Library/Application Support/equibop/themes` |
| Windows | `%APPDATA%\equibop\themes` |
| Linux | `~/.config/equibop/themes` |

3. In Themes, choose **Load missing Themes** if needed and enable the local **Night City 24**. Replace the file to update it.

> [!TIP]
> If GitHub rate-limits the raw URL (theme fails to load, 429), use the local file. The local file works offline with fallback fonts.

</details>

## Preview

![Night City 24 chat preview with an angled yellow channel header and cyan date markers](screenshots/chat.png)

This sample conversation uses the 4.3 stylesheet and fictional messages. The splash below shows version 4.1. The other screenshots show the earlier 3.x layout.

<table>
  <tr>
    <td width="50%">
      <img src="screenshots/home.png" alt="Friends home — black chrome panels, yellow labels, cyan borders" />
      <p align="center"><sub><code>home</code> · Friends / DMs</sub></p>
    </td>
    <td width="50%">
      <img src="screenshots/settings.png" alt="Voice and Video settings in Night City 24" />
      <p align="center"><sub><code>settings</code> · Voice &amp; Video</sub></p>
    </td>
  </tr>
  <tr>
    <td>
      <img src="screenshots/login.png" alt="Add Account login modal in Night City 24" />
      <p align="center"><sub><code>login</code> · Add Account</sub></p>
    </td>
    <td>
      <img src="screenshots/splash.png" alt="Night City 24 custom splash screen" />
      <p align="center"><sub><code>splash</code> · NIGHT CITY 24 loader</sub></p>
    </td>
  </tr>
</table>

## Palette

Night City black, neon yellow, neon red, cyan. Red stays visible but does not eat the whole UI.

| Swatch | Hex | Used for |
| --- | --- | --- |
| [![black](https://img.shields.io/badge/black-000000?style=flat-square&labelColor=000000&color=000000)](#palette) | `#000000` | Panels, backgrounds |
| [![yellow](https://img.shields.io/badge/yellow-fcee0a?style=flat-square&labelColor=fcee0a&color=fcee0a)](#palette) | `#fcee0a` | Channel header, chat labels, composer, categories and friend / DM **names** |
| [![red](https://img.shields.io/badge/red-c5003c?style=flat-square&labelColor=c5003c&color=c5003c)](#palette) | `#c5003c` | Selection, unread indicators and message highlights. Links and unread names use a brighter red (`#ff537c`) for contrast |
| [![cyan](https://img.shields.io/badge/cyan-55ead4?style=flat-square&labelColor=55ead4&color=55ead4)](#palette) | `#55ead4` | Icons, dates, active chrome |

Panel labels use a local condensed font. The theme requests **DM Mono** from Google Fonts and **asciid** from system24 for large headings. Both fonts are optional. If either is unavailable, the theme uses a local monospace font. Panel labels (`nav`, `channels`, `friends`, `user`, …) sit on the wireframe borders.

## What's Inside

| | | |
| :---: | --- | --- |
| `01` | **One file** | `nightcity24.theme.css` — install via link or drop-in. No scripts, no build step, no npm. |
| `02` | **Standalone CSS** | Terminal panels, labels and ASCII titles with no imported stylesheets. |
| `03` | **Night City paint** | Black chrome, yellow idle, red signal, cyan active. Yellow friend and DM names. Discord’s custom name styles can override the color. |
| `04` | **Custom splash** | Slanted **NIGHT CITY 24** lettering with an animated scan line. Reduced motion keeps the line still. |
| `05` | **Terminal home** | Baked `>_` glyph on Home / DMs. No extra icon CDNs. |
| `06` | **Locks included** | Private-channel lock recolor from [KrstlSkll69/vc-snippets](https://github.com/KrstlSkll69/vc-snippets) is already in the file. |
| `07` | **Native layouts** | Discord handles the title bar, Quick Switcher rows, Spotify controls and fullscreen video. |
| `08` | **Chat performance** | A fixed cyan strip marks the current channel or DM. Red markers flag unread messages. Reactions use Discord’s color variables. |
| `09` | **Controls and menus** | Cyan switches, sliders and keyboard highlights. The NC24 mark gives way to long channel topics. |
| `10` | **Equicord plugins** | Long plugin names wrap. ChannelTabs stay still on hover, custom badge colors take priority and Command Palette opens without a full-window blur. |
| `11` | **Friends and Settings** | Yellow page titles, red section headings and cyan selection bars. Friend statuses keep their own colors. |
| `12` | **Profiles** | Yellow handles, red headings and dark activity cards on standard profiles. Custom profile colors, frames and banners keep their artwork. |
| `13` | **Voice calls** | A static grid and red and yellow rings frame camera-off avatars. Custom tile backgrounds, live video and speaking indicators stay under Discord’s control. |
| `14` | **Menus and popups** | Yellow top edges and red frames on menus, dialogs, Inbox, pins and Quick Switcher. Keyboard focus is cyan. Discord’s danger actions stay red. |
| `15` | **Expression picker** | Yellow active tabs and categories, red section labels and a cyan outline around the selected emoji. |
| `16` | **Search** | A yellow result count and page number, red result borders and cyan focus highlights. |

## Compatibility

| Client | Status |
| --- | --- |
| **Equibop** | Checked on macOS with Equicord, BetterFolders and ChannelTabs |
| **Equicord / Vencord on Discord** | Uses the same Discord styles. Separate installs and Windows are untested for 4.5 |
| BetterDiscord / others | Untested |

Discord sometimes renames the CSS classes for individual panels. If a label disappears after an update, include the affected panel and your Discord build in a bug report. The color palette works independently of those classes.

## Customize

Edit the first `:root` block in your **local** `nightcity24.theme.css`. Version 4 replaces the system24 settings with these variables.

| Variable | Default | What it does |
| --- | --- | --- |
| `--nc-font` | DM Mono and local fallbacks | UI and code font stack |
| `--nc-gap` | `14px` | Panel spacing. Allow at least 10px for labels |
| `--nc-labels` | `block` | Set to `none` to hide labels |
| `--nc-line` | `#782735` | Sidebar borders and label backgrounds |
| `--nc-link` | `#ff537c` | Links and unread channel names |

## Quick checks after editing

- Narrow the window in a channel with a long topic. The NC24 mark should shrink while the search field stays accessible.
- Hover several channels. The names and unread dots should stay in place.
- Switch between a busy channel and Friends. Scroll back through older messages, then return to the latest message. The input and member list should remain usable.
- Join and leave voice with a long channel list. The last visible row and the unread button should stay near the bottom of the channels frame, above the voice controls.
- Compare a standard profile with a custom one in the DM sidebar and full view. Check the banner, handle, badges and activity tabs.
- In a call, compare camera-off tiles with a live camera or stream. Check speaking indicators, then let the toolbar fade in fullscreen.
- Check the Friends and user labels and the Add Friend button. Open Quick Switcher with Ctrl+K or Cmd+K and check long results.
- Open a context menu and use the arrow keys to check normal, disabled and destructive actions. Press Escape to dismiss it.
- Search for an emoji and switch tabs. Check the category list, preview and selected item. Open Inbox and Pins to check their titles.
- Search a conversation. Check Filters, Sort, long result counts and pagination at a narrow window width.
- Check on and off switches in Plugins and the sliders in Voice & Video. Long plugin names should wrap without covering the switch.
- Open the emoji picker and navigate a context menu with the keyboard. Check the selected item and focus outline.
- Quit and reopen Equibop. Check for yellow NIGHT CITY lettering, a cyan 24 and a moving line. With reduced motion enabled, the line should stay still.

## Feedback

Bugs, palette nits, Equibop weirdness, feature asks — drop them in Discord.

<p align="center">
  <a href="https://discord.gg/ukdfjvYsKa"><img src="https://img.shields.io/badge/NETWATCH_//_JOIN-discord.gg%2FukdfjvYsKa-55ead4?style=for-the-badge&labelColor=000000&logo=discord&logoColor=fcee0a" alt="Join Discord — https://discord.gg/ukdfjvYsKa"></a>
</p>

<div align="center">

`https://discord.gg/ukdfjvYsKa`

</div>

## FAQ

<details>
<summary><strong>Theme looks sluggish / Equibop stutters</strong></summary>

Check for duplicate local and online copies. Compare the same channel with Night City enabled and disabled, leaving the same plugins running. If the slowdown only happens with Night City enabled, report the view and action that triggered it.

</details>

<details>
<summary><strong>Why does startup still show system24?</strong></summary>

Keep only one copy enabled. The 4.1 theme description starts with “Night City 24 • Animated terminal boot”. If you see the old description, allow a few minutes for the GitHub cache to refresh and fully quit and reopen Equibop. The theme changes Discord’s connection screen. Equibop’s own initial loading window is separate.

</details>

<details>
<summary><strong>Online theme link fails to load</strong></summary>

GitHub sometimes 429s the raw URL. Download the CSS and use **Install from a local file** instead.

</details>

<details>
<summary><strong>Home / DMs is still the Discord logo</strong></summary>

The terminal `>_` icon is baked into this file. Confirm only Night City 24 is enabled, then fully restart Equibop.

</details>

<details>
<summary><strong>Can I keep Midnight or Quick CSS overlays?</strong></summary>

Leave Midnight off. Quick CSS is optional. Disable overlapping snippets when troubleshooting.

</details>

## Credits

- **Original theme:** [refact0r](https://www.refact0r.dev/) — [system24](https://github.com/refact0r/system24)  
  The panel labels, layout and ASCII loader draw on system24 and [Midnight](https://github.com/refact0r/midnight-discord). Version 4 uses its own stylesheet and references system24’s asciid font.
- **Private channel locks:** adapted from [KrstlSkll69/vc-snippets](https://github.com/KrstlSkll69/vc-snippets)
- **Remix / Night City styling:** [TinorNoah](https://github.com/TinorNoah)

Repo: [TinorNoah/nightcity24](https://github.com/TinorNoah/nightcity24)

---

<div align="center">

`NETWATCH // OUT`

**Star the repo if Night City lives on your client.**  
**[Leave feedback on Discord](https://discord.gg/ukdfjvYsKa)** if something breaks or glows wrong.

[↑ back to top](#night-city-24)

</div>
