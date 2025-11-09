# ZSteamTracker
**ZSteamTracker** is a highly advanced and interactive **Steam activity tracking Discord cog** created by **TheHolyOneZ (TheZ)**. It allows Discord server administrators to monitor Steam game data, player statistics, news updates, and user activities — all from within Discord — through an intuitive and dynamic control panel.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# ZSteamTracker

**ZSteamTracker** is a highly advanced and interactive **Steam activity tracking Discord cog** created by **TheHolyOneZ (TheZ)**.
It allows Discord server administrators to monitor Steam game data, player statistics, news updates, and user activities — all from within Discord — through an intuitive and dynamic control panel.

---

## 📦 Features

### 🎮 Game Tracking

* Add and manage **tracked Steam games** by App ID.
* View **current player counts**, **recent news**, and **game details**.
* Enable **auto-refresh** to keep statistics up-to-date.
* Configure per-game settings:

  * Custom notification channels.
  * Role pings for new updates.
  * Player spike alerts (custom thresholds).
  * News announcements (with limit control).

### 👥 User Tracking

* Track specific **Steam users** by their 64-bit Steam ID.
* Monitor user activity and status changes.
* Configure per-user notification channels and roles.
* Toggle individual user status notifications.

### 📰 Steam News Integration

* Automatically fetch latest news posts from Steam’s public API.
* Display news updates in custom embeds.
* Customizable title and format strings for announcements.

### 🔧 Advanced Configuration

* Persistent configuration saved per guild (`data/steamtracker/<guild_id>.json`).
* Full **embed design customization**:

  * Colors, titles, footers, thumbnails, author sections.
  * Toggleable timestamps, compact mode, and image options.
* Regional settings (timezone, language).
* Adjustable cache duration and refresh intervals.
* Configurable permissions and allowed roles.

### 🖼️ Interactive Discord UI

* Built entirely using **Discord’s UI components** (`discord.ui.View`, modals, buttons, and selects).
* Intuitive **multi-panel control dashboard** with live feedback.
* In-app configuration editing via modals — no manual file edits required.
* Export your current configuration as JSON.

---

## ⚙️ Commands

ZSteamTracker is a **hybrid cog**, meaning it supports both **prefix commands** and **slash commands** simultaneously.
You can use it with either interaction type depending on your bot setup.

| Command                                | Aliases               | Description                                             |
| -------------------------------------- | --------------------- | ------------------------------------------------------- |
| `/steamtracker`                        | `/zstrack`, `/zsteam` | Opens the main control panel.                           |
| `/steamgame <appid>`                   | —                     | Get detailed information about a specific game.         |
| `/steamuser <steamid>`                 | —                     | Retrieve information about a specific user.             |
| `/steamsearch <query>`                 | —                     | Search for games by name.                               |
| `/steamnews [appid] [count]`           | —                     | Show latest Steam news (for specific or tracked games). |
| `/steamplayers <appid>`                | —                     | Show current player count for a game.                   |
| `/steamachievements <steamid> <appid>` | —                     | Display user achievements for a game.                   |
| `/steamfriends <steamid>`              | —                     | View a user's Steam friend list.                        |
| `/steamcompare <steamid1> <steamid2>`  | —                     | Compare two Steam users.                                |
| `/steamtop`                            | —                     | Display top tracked games by player count.              |
| `/steamdeals`                          | —                     | Show tracked games currently on sale.                   |

---


### Initial Configuration

1. Run `/steamtracker` or your prefix equivalent (e.g., `!steamtracker`) to open the main panel.
2. Click **🔑 API Settings** and enter your Steam API key.
3. Add games using **🎮 Manage Games**.
4. (Optional) Add users with **👥 Manage Users**.
5. Customize appearance via **🎨 Embed Design**.
6. Set permissions and auto-refresh options.

---

## 🧩 Configuration Storage

All configuration data is stored per guild in:

```
data/steamtracker/<guild_id>.json
```

Each configuration file contains:

* API key
* Tracked games and users
* Embed and visual preferences
* Auto-refresh settings
* Language, timezone, and cache preferences

You can export this configuration directly from the control panel (**💾 Export Config**).

---

## 🔍 Internal Architecture Overview

### Key Classes

| Class                                 | Purpose                                                               |
| ------------------------------------- | --------------------------------------------------------------------- |
| `SteamConfig`                         | Manages guild-specific configuration loading/saving.                  |
| `SteamCache`                          | Handles temporary caching of Steam API responses.                     |
| `SteamAPI`                            | Async wrapper for all Steam Web API endpoints.                        |
| `MainPanelView`                       | Main dashboard with all primary controls.                             |
| `ManageGamesView` / `ManageUsersView` | Add, configure, or remove tracked games/users.                        |
| `EmbedDesignView`                     | Modify embed appearance and message formatting.                       |
| `PermissionsView`                     | Manage which roles can use the control panel.                         |
| `AdvancedView`                        | Access advanced options like cache, language, and refresh behavior.   |
| `ZSteamTracker`                       | Core cog class integrating all views, commands, and background tasks. |

---

## 🔁 Auto Refresh System

ZSteamTracker includes an asynchronous task that periodically refreshes:

* Tracked game player counts and news.
* Tracked user activity status.

The interval and auto-refresh toggle can be customized in **⚙️ Advanced Settings**.

---

## 💾 Export & Import

You can export your current configuration at any time using **💾 Export Config**.
The cog provides the configuration file as JSON, allowing you to back it up or transfer it between servers.

---

## 🧠 Error Handling & Logging

* Configurable **error channel** for detailed trace logs.
* Fail-safe caching prevents API overloads.
* Graceful fallback for unavailable Steam API responses.

---

## 🪪 License Agreement

This project is protected under a **Custom License** by **TheHolyOneZ (TheZ)**.
You **must** comply with the terms described within the code’s header documentation.

### Key Terms

* **Do not modify** or redistribute the source code.
* **Do not remove or alter** any attributions to *TheHolyOneZ*, *TheZ*, *ZygnalBot*, or *ZSteamTracker*.
* **Use only** via authorized channels (official ZygnalBot Marketplace or direct from the author).
* Educational reading of source code is permitted; derivative works are strictly forbidden.

For full details, see the `CUSTOM LICENSE AGREEMENT` section at the top of the file.

---

## ⚠️ Disclaimer

The software is provided **“AS IS”** without warranty of any kind.
Use at your own risk. The author assumes no liability for damages arising from use or misuse of this software.

---

## 👤 Credits

**Developer:** [TheHolyOneZ (TheZ)]
**Website:** [https://zygnalbot.com/extension/](https://zygnalbot.com/extension/)
**Discord:** TheHolyOneZ
**Copyright © 2025**

All rights reserved.



*ZSteamTracker — “Keep your Steam world in sync with your Discord community.”*
