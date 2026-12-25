> **This page is about the older, separate Gambits Revamped (up to 0.1.5d, for XI Forever up to v0.4.30).** It does not fit v0.5.0 or v0.5.7. The current GambitsRevamped is a tab in [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases). Read **[Install and Rollback](Install)** instead.

# Verify Installation

In the extracted package's `gr-installer` folder, open Command Prompt and run:

```bat
gr_run.bat check
```

Select the intended XI Forever folder if asked. For an explicit path, use `gr_run.bat check --game "<your game folder>"` in Command Prompt. The check reports the XI Forever version, package files, hooks, and startup entry. If it reports missing or changed files, do not guess which files to copy. Use [Troubleshooting](Troubleshooting).

This check is about the files on disk. After a successful launch, `/gambit` opening the window only proves the client add-on opened. Check the Status panel to see whether a mate is Ready or Active. A game startup problem before the server runs is not evidence that Gambits Revamped ran.

Screenshot placeholder: `verify-install.png`. Capture a successful check for the matching package and a scratch installation. Hide absolute paths.

**Verification:** Installer and manual checked against release files; v0.4.29 installation and rollback were tested on a copy. This procedure is not proof of gameplay.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
