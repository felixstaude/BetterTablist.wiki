# Better Tablist Plugin Wiki

# **--OUTDATED--**
will update soon
use README.md for information about the plugin and how to use it


Welcome to the **Better Tablist** Wiki! This documentation provides everything you need to know about installing, configuring, and using the Better Tablist plugin for Minecraft servers. The plugin allows for animated, personalized, and dynamic tablists per player, and supports PlaceholderAPI.

---

## ✨ Features

- Animated header/footer with optional random order
- Static fallback header/footer
- Placeholder support (custom & PAPI)
- Reload config via command
- Personal tablist module (per-player customization)
- Global tablist control via `global.yml`
- Modular system to enable/disable features
- Custom PlaceholderAPI expansion (`%tablist_world%`, `%tablist_time%`, etc.)

---

## ⚙ Configuration (config.yml)

```yaml
modules:
  animation: true
  random_order: true
  easter_eggs: false
  personal_tablist: true

server_tag: citybuild
personal_tablist_scope: global
global_personal_storage_path: "../../network/tablist/tablists/"

use_animated_header: true
animated_header_interval_ticks: 100
animated_header_random_order: false

use_animated_footer: true
animated_footer_interval_ticks: 200
animated_footer_random_order: true

update_interval_ticks: 10

animated_header:
  -
    - "&f"
    - "&l&6Welcome, &e{player}&6! 💎"
    - "&7World: %tablist_world%"
    - "&aCustom Time: &f%tablist_time%"
    - '&f'
  -
    - "&f"
    - "&b&lDon't forget to vote! 🎉"
    - "&eUse &f/vote &eto earn rewards."
    - "&f"
  -
    - "&f"
    - "&d&nJoin our Discord! 🔗"
    - "&9discord.gg/yourserver"
    - "&f"

animated_footer:
  -
    - "&f"
    - "&6Use &f/daily &6to claim your reward! 🏆"
    - "&7Available every 24 hours."
    - "&f"
  -
    - "&f"
    - "&aFollow us on socials! 📱"
    - "&f@YourServer on everything."
    - "&f"

header:
  - "&f"
  - "&aOnline: &b{online} 👥"
  - "&7Your Playtime: &f{time} ⏱️"
  - "&f"

footer:
  - "&f"
  - "&eWebsite: &fwww.yourserver.com 🌐"
  - "&eDiscord: &fdiscord.gg/yourserver 🔗"
  - "&f"
```

---

## 📁 Global Configuration (global.yml)

Located in `../../network/tablist/global.yml`

```yaml
enable_personal_tablist: true
personal_tablist_scope: global
global_personal_storage_path: "../../network/tablist/tablists/"
allowed_server_tags_for_personal_tablist:
  - citybuild
  - lobby
```

---

## 📃 Personal Tablists

If enabled, players can set their own tablist content using commands.

### Storage:
Saved in `../../network/tablist/tablists/{uuid}.yml`

### Supported Fields in Player Config:
```yaml
use_personal_tablist: true
header:
  - "&aHello"
  - "&bWorld"
footer:
  - "&eFooter Line 1"
  - "&fFooter Line 2"
animation: true
random_order: false
header_interval: 60
footer_interval: 80
```

---

## ⚖ Commands

### Admin
- `/tablistreload` — Reloads the config.yml and resets animations
  - Permission: `tablist.reload`

### Player (if `personal_tablist` module is active)
- `/tablist enable` — Enable your personal tablist
- `/tablist disable` — Disable your personal tablist
- `/tablist toggle` — Toggle on/off
- `/tablist clear` — Clear your header and footer
- `/tablist setheader <line> <text>` — Set header line (starts at 1)
- `/tablist setfooter <line> <text>` — Set footer line (starts at 1)
- `/tablist animation <true|false>` — Enable or disable animation
- `/tablist random <true|false>` — Enable or disable random frame order
- `/tablist interval <header|footer> <ticks>` — Set animation interval in ticks

All commands require the permission `tablist.personal`

---

## 🔑 Permissions

```yaml
tablist.reload:
  description: Allows reloading the config
  default: op

tablist.personal:
  description: Allows managing personal tablist
  default: true
```

---

## ✨ PlaceholderAPI

Custom placeholders provided by the plugin:

- `%tablist_world%` — Current world name
- `%tablist_hello%` — Returns `Hello <Player>`
- `%tablist_time%` — Custom time placeholder (to be implemented)

Also supports custom `{placeholders}` in the config.

---

## 💪 Performance

- Highly optimized for large networks
- Per-player tablist is cached and read from file only on change
- Global and local config separation
- Update ticks run every 1 tick (only if animation is enabled)

---

## 🔧 Setup

1. Place the plugin JAR into the `plugins/` folder
2. Start the server
3. Edit `config.yml` and optionally `global.yml`
4. Reload with `/tablistreload` or restart

---

## 🤔 FAQ

**Q: Can I disable personal tablists for certain servers?**  
Yes! Use `server_tag` in `config.yml` and define allowed tags in `global.yml`.

**Q: Where are player configs stored?**  
By default, in `../../network/tablist/tablists/{uuid}.yml`

**Q: Can I use PlaceholderAPI?**  
Yes! If PlaceholderAPI is installed, all `%placeholders%` will be parsed.

---

## 🛠️ Roadmap

- GUI for personal tablist editing
- Auto-completion for commands
- Animated transitions
- More built-in placeholders

---

## 🎉 Thanks

Thanks for using Better Tablist! Contributions, issues and feedback are welcome!

