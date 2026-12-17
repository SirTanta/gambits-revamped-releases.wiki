# Troubleshooting

| What you see | What to check |
| --- | --- |
| Installer refuses a version or file | Stop and verify the matching release and exact game folder. If it reports an unfamiliar hook, keep the file and capture the refusal. Do not force the install. |
| Installer reports a damaged package | Read the [SHA-256 instructions](Downloads), re-download if needed, and extract the whole package without changing its line endings. |
| Installer says something is still running | Close the named launcher, game, or server processes before retrying. |
| `/gambit` does not open | Check the add-on load, then use `/addon load GambitsRevamped` and read any chat error. `/gambit errors` can help when the add-on is loaded. |
| Window opens, but no mate acts | Confirm the intended mate is Active, the row is on and eligible, and a required target is present. Read **Why she did not act** on Status. |
| Saved rows seem missing | Reopen the intended mate and job list, and check whether Save was confirmed. Avoid assuming a view change deleted the saved file. |
| The game updated and the window is still there | Run [Verify Installation](Verify-Installation), then [Recover Hooks](Recover-Hooks) if necessary. |

## v0.4.30 returns to Ready to Play

A game-data download that is actively progressing is different from a check that finishes and returns to Ready without starting the server. The read-only symptom check is `logs/launcher.log`. If the launcher reports an older client, finishes checking, and returns to Ready without updating it, do not assume more waiting or a Gambits Revamped re-install will resolve it. Preserve the log for the appropriate support channel, and remove private details.

Screenshot placeholder: `launcher-ready-loop.png`. If the issue can be reproduced safely, capture only the relevant sanitized status and log lines; do not include accounts or machine paths.

**Verification:** Based on the player manual, installer checks and reported test limitations. Do not treat a listed item as played in game.

Gambits Revamped 0.1.5c has not been played in game on XI Forever v0.4.30.

[Latest release](https://github.com/SirTanta/gambits-revamped-releases/releases/latest) | [All releases](https://github.com/SirTanta/gambits-revamped-releases/releases)
