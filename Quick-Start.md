This document provides a brief introduction to using Bag of Tricks, but doesn't include a lot of detail, nor does it cover all of the features. It's recommended to check out the full documentation for the best experience!

# Tracker Overview

Let's take a quick tour of the tracker page to understand what everything is:

<img width="1450" height="869" alt="image" src="https://github.com/user-attachments/assets/dfb31856-e67e-4613-ac15-e303532d6821" />

There are 4 main areas of interest:

1. Along the top, you can search for enemy monsters to add to combat. You can also add player characters from here.
2. Beneath the monster search bar, there's a "Saved Encounters" pane. This lets you quickly load up pre-created encounters to speed up gameplay during sessions.
3. Beneath the encounter panel, is the initiative tracker. This shows you the basic combat stats of any creatures or players currently in combat. In the screenshot, we've already loaded two enemies into the tracker.
4. Finally, the parchment-coloured block to the right is the statblock panel. When you click on a monster in the initiative tracker, that creature's statblock will be displayed here, letting you quickly reference the creatures abilities, traits, and attacks, without having to switch to another browser tab.

Now that we have a basic idea of what everything on the page does, we can get into it!

# Adding Monsters

Adding monsters is pretty easy: simply search the monster name in the search bar at the top, and then click the circular "+" button beside it. As you type, you'll see suggested auto-completions to indicate which monster to add, making it easy to quickly find the one you need. Here's me looking for some Yuan-Ti monsters:

<img width="1302" height="583" alt="image" src="https://github.com/user-attachments/assets/88ee3e5e-be43-4d17-b4bd-808f9dce70bc" />

By typing "yuan", I got a list of suggestions. Once I click one of those suggestions, I can hit "Enter" or click the round "+" button to add them to the tracker. The monster you chose persists, so you can add more than one by just clicking the button again.

> **TIP:** Adding a lot of the same monster individually can slow combat down! If you want your players to fight many of the same creature, you may be better off adding them as a *mob*. See the full documentation for details on that!

## Adding Players

Adding players is just as easy. Clicking the "Add Players" button beside the monster search bar will open a pop-up modal, where you can add or remove specific player characters:

<img width="951" height="311" alt="image" src="https://github.com/user-attachments/assets/e2cd2844-81b0-4c1d-aa60-40a514a6b4b3" />

You'll probably notice that when a player character is added to the tracker, you can edit their AC and Initiative. This is by design - since player ACs change often, and players roll their own initiative.

# Starting Combat

## Initiating

Start by having your players roll initiative, then enter those values into their respective initiative boxes. Then, click the "Roll Initiative" button at the bottom of the tracker - this will automatically roll initiative for all the monsters in the encounter. Review them and make sure you're happy with them - if not, you can manually re-roll a aingle monster's initiative by right-clicking on the monster and selecting "Reroll Initiative".

Once you're happy, click "Order" to sort the tracker entries from highest to lowest initiative. You are now ready to start combat!

## Running Combat

### Advancing Turns

The tracker uses a thin red marker at the right side to keep track of whose turn it is. You can advance the marker forward or backward using the arrow buttons at the bottom right of the tracker. In the screenshot below, it's currently the Balor's turn.

<img width="860" height="337" alt="image" src="https://github.com/user-attachments/assets/4e027269-f0b0-4ecc-bc44-7c39873661e2" />

### Damage Calculations

Adding or subtracting hit points is a simple process. Each combatant has an HP box that can be edited. You can edit it in 2 ways, depending on what's easier in the moment:

1. You can add a relative amount of HP; to do so, simply type the amount you wish to add or subtract, such as "+8" or "-17", then hit the Enter key. The total hit point value will update to reflect the change.
2. You can set the HP to a specific amount; to do so, just type the desired final HP value in the box **without** any leading plus or minus signs.

If you reduce an enemy to 0 hit points or less, that enemy will gain the "Incapacitated" status. When this happens, future turns in combat will skip this enemy. **Don't delete the enemy just to clean up the tracker**; the total encounter XP is based on the number of incapacitated enemies, so removing them will actually deprive your party of their hard-earned XP!

### Totaling XP

Finally, combat is finished! But how much loot did your players get? Above the statblock panel is a tab labelled "Encounter Loot" - click that to get a breakdown of how much XP (and maybe what loot) your party earned.

The tracker *does* make an attempt at earning your party some loot, but it's very based. Gold is based on the CR of the creature, and if it had any weapons or armour that were recognized as items a player could purchase, there's a small chance they could drop them. If you have questions about how that process works, or what alternative loot options are available, check out the dedicated section on Loot Tables later in the docs.

# What next?

By now, you should have a very basic understanding of how to run simple encounters using Bag of Tricks. The next step is to read more about how to manage players, so you can run combat with your own PCs instead of using the sample ones provided. After that, I encourage you to read more about the other features the tracker provides, like adding mobs or fine-tuning XP generation!