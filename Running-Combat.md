> This page assumes you've read the Getting Started page; if not, some of the concepts here may be confusing!

Here we discuss some of the more advanced initiative tracking features.

# Renaming Enemies

You may have noticed that you can click on the name of an enemy in the tracker and edit it as you like. This feature is designed to make it easy for you to keep track of which enemies are which when you have multiple of the same type on the battlefield. Some common reasons to treat them differently include:

- One of them has some special significance to the encounter (such as running away with an item the party needs)
- You are using minis and want to keep track of which mini is associated with which enemy
- One might be an NPC that uses a regular monster stat block

# Mobs

Mobs are a useful mechanism for DMs to run combat with large numbers of the same enemies. Common examples include hordes of undead, swarms of monsters, or groups of soldiers on the battlefield. They are an optional rule set described in the Dungeon Master's Guide. At it's core, mob combat is designed to reduce the amount of work needed to include many enemies. In particular, it minimizes dice rolls, and treats the collective mob as a single enemy with an enlarged hit point pool.

## Adding a Mob

To add a mob, first add a single enemy, then right-click the enemy in the tracker, select "Adjust Mob Size", and adjust as needed. You'll notice that the hit points in the tracker will update to a larger number, and under the enemy's name, there is also now a fraction showing how many members of the mob there are.

<img width="1633" alt="firefox_mHrDIOyyPE" src="https://github.com/user-attachments/assets/e90b3122-2dbe-4dc0-8b29-bf8771db6bb9" />

## Using Mobs

When a creature has a mob size greater than 1, the creature's statblock is adjusted so that any bonus (attack bonus, skill modifier, etc.) listed in the statblock is displayed in light-blue. Hovering over the blue text will reveal a table indicating what number of the mobs would pass or fail a specific die roll.

For example, when hovering over an attack bonus, use the table's top row to find the target's AC; the bottom row then shows how many members of the mob can land an attack on the target. If the mob must make a saving throw or skill check, hover over the appropriate skill modifier and then find the DC on the top row to see how many members of the mob pass the check.

<img width="1584" alt="firefox_1x8Y2HvrRh" src="https://github.com/user-attachments/assets/942d00dd-3ef1-4277-acf1-b041ac654fce" />

# Saving and Loading Encounters

You can create encounters ahead of time and then load them during a session to cut down on overhead on the day-of.

## Creating a Saved Encounter

First, simply add all the creatures you want in the encounter to the tracker. Then, click "Save Encounter" at the bottom. You'll be prompted to give the encounter a name, and optionally a description, then you can save it.

The following tracker data is recorded when an encounter is saved:

- Which creatures are on the tracker
- Mob sizes for all creatures (if they are mobs)
- Whether the creature should be counted toward XP and loot totals

Note that the following information is NOT saved:

- Custom names for each enemy
- Values of hit points or initiative
- Active status effects (conditions)
- Any player characters currently in the tracker

## Loading Encounters

When an encounter is saved, it will be listed in the Saved Encounters box above the tracker. Double clicking any of them will automatically remove any enemies in the tracker, and add all the creatures in the encounter instead. Any player characters on the tracker will remain in place.

<img width="1014" alt="image" src="https://github.com/user-attachments/assets/92c3a66f-0174-4c0a-b6db-690c89117a27" />

## Deleting Old Encounters

When you no longer need an encounter, you can delete it by clicking the "x" button in the encounter listing.

<img width="1014" alt="image" src="https://github.com/user-attachments/assets/7d4c1632-48c1-4317-a8e3-0040e46fba33" />

# Smaller Features

## Adding Status Effects

Status effects can be applied to any creature in initiative by clicking the round "+" button in the tracker. You can then search for any valid 5e condition name and add it to the creature. You'll see a symbol appear in the tracker next to the creature indicating what conditions it has. Mousing over the symbol reveals a tooltip with a quick description of what the status does.

There is no hard limit to the number of statuses you can apply to a single creature at the same time. To remove a status, just click the symbol.

<img width="1609" alt="firefox_zUftuBiXNK" src="https://github.com/user-attachments/assets/7b521a93-bb12-41c2-9c3b-862fbd0c3e39" />

## Rerolling Initiative

Monster initiative is rolled automatically when you click "Roll Initiative" at the bottom of the tracker. However, you can re-roll for a single monster, if desired, by right-clicking the monster and selecting "Reroll Initative". You'll need to click "Order" again.

# Adjusting Loot and XP

You can control whether an enemy should drop loot or be counted towards the total XP for the encounter by right-clicking the enemy and using the checkboxes.

<img width="765" height="408" alt="image" src="https://github.com/user-attachments/assets/ad6344fb-cac1-4c88-99d8-de981c0b38a4" />
