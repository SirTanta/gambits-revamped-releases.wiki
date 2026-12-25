> **This page is about the older, separate Gambits Revamped (up to 0.1.5d, for XI Forever up to v0.4.30).** It does not fit v0.5.0 or v0.5.7. The current GambitsRevamped is a tab in [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases). Read **[Install and Rollback](Install)** instead.

# Uninstall the Server Startup Entry

The uninstall command is intentionally narrower than [Restore](Restore). It backs up `server/modules/init.txt` and removes recognized Gambits Revamped startup entries. It leaves the installed files, hook changes, Ashita load line, and launcher setting in place.

Close the launcher, server, and game. In Command Prompt in the package's `gr-installer` folder, preview the change:

```bat
gr_run.bat uninstall --dry-run
```

If the preview names the intended folder and change, run `gr_run.bat uninstall`. If it chooses the wrong folder, use `--game` with the correct folder. Restart the server when finished. This is a command, not a button in the add-on.

Screenshot placeholder: `uninstall-dry-run.png`. Capture the exact dry-run output from a scratch install before running the actual command.

**Verification:** Installer and manual checked against release files; v0.4.29 installation and rollback were tested on a copy. This procedure is not proof of gameplay.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
