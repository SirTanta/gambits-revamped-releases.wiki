> **This page is about the older, separate Gambits Revamped (up to 0.1.5d, for XI Forever up to v0.4.30).** It does not fit v0.5.0 or v0.5.7. The current GambitsRevamped is a tab in [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases). Read **[Install and Rollback](Install)** instead.

# Recover Hooks After an XI Forever Update

An XI Forever update can replace the files that carry the Gambits Revamped hooks. The add-on window may still open even though the server part no longer loads.

1. Check the current XI Forever version, and confirm that a Gambits Revamped release names it.
2. Close the launcher, game, and server. Run the matching package's read-only [installation check](Verify-Installation).
3. If the hooks are missing, use the patch "update from live v0.4.30" from the [0.1.5c release](https://github.com/SirTanta/gambits-revamped-releases/releases/tag/v0.1.5c) (run DRY_RUN.bat first, then APPLY.bat; REVERT.bat undoes it), or use the matching [Full Installer](Full-Installer). Review the plan before approving.
4. Run the installation check again and start the server only after the install finishes.

Do not use the "update from 0.1.5b" patch for this job, because it changes only add-on files and does not put hooks back. If the installer refuses an unfamiliar file, preserve that file and stop rather than replacing it by hand. See [Troubleshooting](Troubleshooting).

On v0.4.28, v0.4.29, and v0.4.30 the expected server paths are `server/modules/custom/lua/squad.lua`, `server/modules/custom/lua/squad_idle.lua`, and `server/modules/init.txt`. A file check by itself does not prove that the game will launch.

**Verification:** Installer and manual checked against release files; v0.4.29 installation and rollback were tested on a copy. This procedure is not proof of gameplay.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
