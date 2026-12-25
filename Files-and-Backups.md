> **This page is about the older, separate Gambits Revamped (up to 0.1.5d, for XI Forever up to v0.4.30).** It does not fit v0.5.0 or v0.5.7. The current GambitsRevamped is a tab in [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases). Read **[Install and Rollback](Install)** instead.

# Files and Backups

Paths below are relative to the XI Forever game folder unless noted.

| Location | What it is for |
| --- | --- |
| `Ashita/addons/GambitsRevamped/` | Client add-on and its files. |
| `Ashita/config/addons/GambitsRevamped/` | User settings, exported data, and local debug or error files. |
| `server/modules/custom/lua/gambitsrevamped/` | Namespaced Gambits Revamped server code on the current package. |
| `server/modules/custom/lua/squad.lua` and `squad_idle.lua` | Two server hook files for supported v0.4.28, v0.4.29, and v0.4.30 packages. |
| `server/modules/init.txt` | Server startup list; carries the Gambits Revamped engine entry after a successful install. |
| `Ashita/scripts/xiforever.txt` | Client startup script; can carry the add-on load entry. |
| `config/revamped.json` | Launcher setting that the full installer may update. |
| `backups/gambits-revamped-<date>-<time>/` | Installer backup and receipt for that run. |
| `logs/launcher.log` | Launcher messages, not an add-on install receipt. |

The extracted release ZIP has its own `gr-installer/` directory. Keep it next to its batch files. Keep installation backups until you are done testing. A [Restore](Restore) is for the affected installer files; it is not a backup of your whole world or of all player settings.

**Verification:** Installer and manual checked against release files; v0.4.29 installation and rollback were tested on a copy. This procedure is not proof of gameplay.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
