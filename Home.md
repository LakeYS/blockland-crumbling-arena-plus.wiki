This game-mode adds numerous enhancements to TheBlackParrot's Crumbling Arena game-mode for Blockland.

This version of the game-mode was modified from the one available here: https://forum.blockland.us/index.php?topic=237666.0

# Change Log
* Removed "sun exploded" modifier
* Updated the HUD. It is now on by default with a new font
* Improved the remaining bricks display on the HUD. Bricks are now immediately removed from the count when stepped on
* The time it takes for the arena to become unstable is now based on the player count
* Player deaths are now recorded
* Added the /stats command
* Fixed "Set::getObject index out of range on BrickGroup_888888" console spam
* Added "slowpoke" and "speed" modifiers
* The game-mode now records how many bricks you destroy. You can view this with the /stats command.
* Added low gravity modifier
* Improved the fake kill effect; Bricks now stay visible for about three seconds after being destroyed. Destroyed bricks turn transparent to avoid obstructing player view
* Added an achievement system
* Added an RTB pref to toggle music

# Achievements
Credit to KnockedOnWood (168791) and other various players for helping with achievement ideas.
* **Winner!** - Win a game against four players or more
* _(Not implemented)_ **Pacifist** - Win a round of swords without killing anyone (with at least four active players)
* **Nerf This!** - Die from an explosive brick
* _(Not implemented)_ **Worm** - Tunnel under the arena and dig your way back to the surface! *(This won't be easy to implement.)*
* _(Not implemented)_ **Totally Unfair!** - Tie with another player
* _(Not implemented)_ **Determined** - Survive with only 10% of bricks remaining. (with at least two active players) *(Percentage subject to change)*
* **Cautious** - Win a normal round by only touching bricks on the top layer. (with at least four active players)
* **Mario** - Jump on someone's head
* _(Not implemented)_ **Super Mario** - Jump on two heads in a row
* _(Not implemented)_ **Peace Treaty** - Drop your weapon in a sword or broom round
* _(Not implemented)_ **WEEEEEEEEE!** - Survive an explosive brick

## Mode Achievements
These may be removed from the game-mode soon.
* **Broom Fighter** - Win a push broom round (with at least four active players)
* **Giant** - Win a giants round (with at least four active players)
* **Ant** - Win a tiny round (with at least four active players)
* **Askew** - Win an unstable round (with at least four active players)
* **Sword Fighter** - Win a swords round (with at least four active players)
* **Hedgehog** - Win a speed round (with at least four active players)
* **Snail** - Win a slowpoke round (with at least four active players)
* **Horse** - Win a horse round (with at least four active players)
* **Astronaut** - Win a space round (with at least four active players)

# Optional Stuff

## Music
A random song from your music list is chosen for each round. You can configure your music by editing the list in the Custom game-mode. You can turn music off by typing */toggleMusic* or with the RTB pref.

## Hats
If Server_HatMod is in your add-ons folder, the game-mode will automatically enable it along with all of your hats!