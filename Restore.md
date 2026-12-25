> **This page is about the older, separate Gambits Revamped (up to 0.1.5d, for XI Forever up to v0.4.30).** It does not fit v0.5.0 or v0.5.7. The current GambitsRevamped is a tab in [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases). Read **[Install and Rollback](Install)** instead.

# Restore from Backup

Use Restore when you want to undo a particular installation, not simply turn off Gambits Revamped's server startup entry. Close the launcher, server, and game first.

1. Open `Restore XI Forever.bat`, or use `RESTORE THIS BACKUP.bat` inside the intended backup folder.
2. Select the backup that corresponds to the install you want to undo. Read the full rollback message before proceeding.
3. Let Restore check the backup. Do not try to complete a failed restore by hand unless you know exactly which backup and files you are using.

Restore puts the files that install replaced back to their backed-up bytes and removes files that install added. It is not a snapshot of your whole game folder. A later edit to one of the files being restored is not kept in the active file. The restore can archive the later version and identify it in the results. Check that output before reintroducing another add-on's changes.

For a smaller change that keeps the installed files, see [Uninstall](Uninstall).

Screenshot placeholder: `restore-backup-picker.png`. Open Restore on a scratch installation with more than one backup and capture the picker before choosing.

Screenshot placeholder: `restore-results.png`. Capture the scratch restore's final summary, with paths redacted.

**Verification:** Installer and manual checked against release files; v0.4.29 installation and rollback were tested on a copy. This procedure is not proof of gameplay.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
