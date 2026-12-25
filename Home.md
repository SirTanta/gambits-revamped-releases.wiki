# GambitsRevamped

**Tell each mate what to do and when, one line at a time.**

> **Version 0.1.5d and everything before it is the older, separate edition.** Those downloads stand on the [Releases page](https://github.com/SirTanta/gambits-revamped-releases/releases) of this repository. They were made for older versions of XI Forever, up to v0.4.30. **They do not fit v0.5.0 or v0.5.7.** The current version is 0.2.19. It comes inside TantaSuite: [download TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases).

For XI Forever Offline **v0.5.0** and **v0.5.7** (TantaSuite 0.1.8 was tried there in the game only briefly). Version 0.2.19.

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

> **This is an alpha.** Things can go wrong. The setup keeps a copy of every file it changes. It can refuse a way back after an update of XI Forever, or when a saved copy is damaged; **Remove everything** takes TantaSuite out then: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove). I used an earlier test build, 0.2.8, in my own game. Read [Known limits](Known-limits) first.

**What ran where.** XI Forever v0.5.0: on a test server, with mates and fights, without the game's window. v0.5.7: the files were compared, the offline tests ran with them, and the server was started with TantaSuite in it. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7.

![Activate the squad](media/gambits-activate.gif)

*A drawing with made-up mates, not a picture from the game.*

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. How to install it, and the way back: [the TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | Its wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [wiki](https://github.com/SirTanta/squads-revamped-releases/wiki) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [wiki](https://github.com/SirTanta/camp-revamped-releases/wiki) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [wiki](https://github.com/SirTanta/wayfarers-releases/wiki) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [wiki](https://github.com/SirTanta/tantatac-releases/wiki) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [wiki](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## What it is

GambitsRevamped lets you write what each mate of your squad does, in short lines. A gambit is one line: who it is about, when it applies, and what to do. "Ally under 50% HP: Cure." Your mate reads the list from the top and does the first line that fits. Gear for your mates and for your own character is in the same tab.

## Where it comes from

GambitsRevamped started from **Gambits**, XI Forever Offline's own add-on (version 0.2.2). The window, the job tabs, and Export and Import began there, and its authors keep their rights to them. The squad mates themselves are the work of the XI Forever Offline team. The rules for what a mate can do are partly code from their server, and the game data behind the lists was read from its files. Gear for mates follows XI Forever's own gear sets: the moments and their words, the rules for pieces that do not go together, and which stats count. That server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. Four colour themes come from **FFXIPort** by wildthing.

I rebuilt and extended it. My part: many more conditions and actions, places to stand, skillchains between mates, gear sets and rules for your own character, and its place in TantaSuite. Thank you to all of them. The XI Forever Offline team did not make GambitsRevamped and does not support it: please bring problems with it to me, not to them. The full list is in [LICENSE-AND-CREDITS](https://github.com/SirTanta/gambits-revamped-releases/blob/main/LICENSE-AND-CREDITS.md).

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: mates who cure when I say so, sing the songs I picked and stand where I want them.

## Start here

| Page | What it is about |
|---|---|
| [Install](Install) | What you need, installing it, and the way back |
| [First steps](First-steps) | From an empty window to a mate who cures you |
| [The squad bar](The-squad-bar) | Every button at the top of the tab |
| [A mate's list](A-mates-list) | Lists, saving, copying, importing |
| [Gambits, line by line](Gambits-line-by-line) | Targets, conditions and actions, and how a list is read |
| [Where mates stand](Where-mates-stand) | Places in a fight, and why somebody does not go there |
| [Your own character](Your-own-character) | Lists for you, OFF until you switch them on |
| [Ask the squad](Ask-the-Squad) | Ask for a spell with one press |
| [Gambit rows and Status](Gambit-rows-and-Status) | Every line on one page, and why nothing happens |
| [Options](Options) | One control at a time |
| [Gear for your mates](Gear-for-your-mates) | Sets that change their stats |
| [My gear](My-gear) | Sets for your own character |
| [With the other add-ons](With-the-other-add-ons) | Camp, Squads and Tactician beside GambitsRevamped |
| [Troubleshooting](Troubleshooting) | What the messages mean |
| [Known limits](Known-limits) | What is missing or not proven |
| [Changes](Changes) | What came with which version |

## Good to know

- **Sneak Attack and Trick Attack:** how they work together still has bugs. I am working on them.
- **With Camp:** how your mates behave at a camp still has bugs. I am working on them.
- **OFF means never.** A line that is OFF does nothing, whatever else is true.
- **Your character is yours.** I never move, target or engage your own character for you.
- **Your mates go back when you say so.** Stop, or unload GambitsRevamped, and XI Forever plays them again.
- **The moving pictures** are drawn offline by the add-on's own window code. The words, places and colours are the real ones, the squad and the answers are made up.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification) of the TantaSuite wiki.

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta and I make this on my own. It is not made or supported by the XI Forever Offline team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
