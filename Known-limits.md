# Known limits

I would rather tell you here than let you find out.

## How far it was tested

- **Sneak Attack and Trick Attack:** how they work together still has bugs. I am working on them.
- I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. I have used an earlier test build, 0.2.8, in my own game, with a Thief, Bard, Samurai, White Mage and Black Mage. Most fixes since then come from that play and have not been seen in the game yet.
- 0.2.19 ran on a test server of XI Forever v0.5.0, without the game's window: Activate and Stop, switching and moving lines, a cast, a weapon skill, gear for mates, lines that walk a mate, asking in party chat with lines ON and OFF, a camp fight, lines of Tactician, and coming along after a fight.
- One fix was not seen there: a mate stops sooner when walking around a wall to see somebody. In the test runs no healer had to do that. It was checked offline.
- XI Forever v0.5.7: everything GambitsRevamped uses on the server side is still there. It starts on a v0.5.7 server. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. **v0.5.7: do not update past it yet. v0.5.8 is not supported.**
- Everything else was checked **offline**, on a stand-in for the game. The [release notes](https://github.com/SirTanta/gambits-revamped-releases/releases) mark each feature.

## What is missing

- It runs **New** mates only.
- Resting, food, pets and turning to face something stay with XI Forever.
- Lines that pull are there and not tested.
- Mates' gear: the stats changed on a test server. In the game itself I have not confirmed it yet.
- A line that changes to another spell at a later level does not exist yet.
- The lookup in an offline game wiki is not in the package.

## Rough edges

- The tab and many texts say "Gambits". They mean my GambitsRevamped, not XI Forever's own Gambits.
- A mate who slept at a camp may be moved by a gambit about ten seconds late after waking.
- A mate you told to stay can follow you instead. This is rare: it needs a gambit that makes the mate follow, sleep in a fight, and GambitsRevamped let go of the mate just then. Tell the mate to stay again.
- On v0.5.7 XI Forever heals by other numbers, so a mate may pick a cure one size too big or too small.
- A mate who already stood still for good before 0.2.15 is not repaired by it. Tell that mate to follow once, or call the mate again.
- From level 60 the Thief closes a skillchain from behind the tank with Trick Attack alone.
- If nobody can cast what you asked for because it is switched off, it is not always said.
- Some texts call every mate "she". I am changing that.
- With the tank stepping around a monster close by, a Thief or Samurai may take short steps.
- A lot of text at once takes time: the box sends about two lines a second for all add-ons together.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues

Say that it is about GambitsRevamped, which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.
