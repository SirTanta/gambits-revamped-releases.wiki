# Gambits, line by line

![Change a gambit](media/gambits-edit-line.gif)

*A drawing with made-up mates, not a picture from the game.*

| Part | Question | Example |
|---|---|---|
| Switch | May it happen at all? | ON |
| Target | Who is it about? | Ally lowest HP |
| Condition | When? | HP under 50% |
| Action | What? | Cure |

## Targets

Self, Ally tank, Ally healer, Ally mage, Ally fighter, Ally, Ally lowest HP, Ally knocked out, Party, Party leader, Foe, Camp, Fight, Never use and Other. Each job shows the ones that make sense for it.

## Conditions

One question: HP or MP under a number, TP over a number, a status that is there or missing, something about the monster. In the detailed view you can also type **From level**, so a line waits until the mate is high enough.

## Actions

A spell, a song, a job ability, a weapon skill, a shot, an item, or a walk to a place. The list has folders and a search box.

**Never use** is special. It never acts. It forbids something, for example area weapon skills.

## How a list is read

1. The mate starts at the top, about once a second.
2. The first line that can act is done. The rest waits for the next turn.
3. A line is passed over when it is OFF, when its condition is not true, or when the mate cannot do it now: not learned, too low a level, no MP, still recasting.
4. One order at a time. While one is out, nothing else is ordered.

So put what is urgent first.

### An example

This shows the idea. It is not a list that ships.

1. Self: HP under 30% > Use: Hi-Potion
2. Ally lowest HP: HP under 50% > Cure
3. Ally: missing Protect > Protectra

If the first line does not fit, the second is tried, and so on.

## Good to know

- A bigger cure that cannot be cast yet steps down to the next one.
- A weapon skill can wait on purpose, for example until the tank has the monster or a partner is ready for a skillchain.
- Items come from the mate's own bag.
- A tank Provokes a second monster off a friend from up to 16 yalms, as far as the server allows.

## Lines a New mate cannot do yet

They look OFF, and the black strip says why. Your saved list keeps them.

- **Resting** and **food**. XI Forever goes on doing both.
- **Pets**: XI Forever runs them.
- **Turning** to face something.
- **Wear** lines in a mate's list. Use [Gear for your mates](Gear-for-your-mates).

Lines that pull can be switched on. I have not tested them.
