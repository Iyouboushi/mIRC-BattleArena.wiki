***
### 3.1  
***
- Added the RngRune that has EnhanceRanged as an augment.
- Added a new special boss battle type: Dinosaur.
- Added a new system.dat setting: EnableDinosaurs=true/false  If set to false the dinosaur special boss battle won't happen
- Added a new system.dat flag: AllowPlayerAccessCmds=true/false  If set to false, players won't be able to control others
- Added a new system.dat flag: AllowAuctionHouseTopicChange=true/false  If set to true, the auction house will attempt
  to change the channel's topic on each new auction that comes up.
- Added the bot admin command: !toggle playerAccessCmnds  -- Will turn player access commands on/off
- Added the bot admin command: !toggle damage formula -- Will toggle between the damage formulas
- Added the bot admin command: !force system default check  -- will force the bot to do a system.dat defaults check
- Added the bot admin command: !toggle auction house topic change -- Will toggle the auction house topic change on/off
- Added the bot admin command: !motd add messagehere -- Will change the motd
- Added the bot admin command: !motd remove -- Will remove the motd
- Added a new item type: IncreaseWeaponLevel.  This item type can be used to increase a player's weapon level up to 500
- Added the various damage formulas that have been used throughout the bot's history: 1.0, 2.0, 2.5 and 3.0.
- Added the Dungeon system. 
- Added the Dragon Hunt system.
- Added the Bounty system. The game will pick a random boss and if that boss is killed an orb bonus will be applied to
  the battle.  It will pick a new bounty immediately after the old one has been claimed.
- Added the Dinosaur special boss battle type
- Added the Predator special boss battle type
- Added the Torment battle type. Using Torment Orbs players can enter a 3-wave battle against any enemy in the game.
  Winning will result in items that can be used to craft high level equipment and items.
- Added the !Rest command. This command can be used by players on their turn to skip their turn. It does nothing else.
- Added the !battle style command. This command can be used in battle to see the current style rankings of everyone in
  the battle. In the event that two peolpe have the same rating it shows them in the order of highest style points.
- Added the !npc news command. This command will show the players the latest NPC kidnappings and rescues/arrivals
- Added the !motd command. This command will show the current admin-set message to the player
- Added a new flag for monsters/npcs/bosses:  IgnoreElementalMessage. It goes in [info]  and if it's set to true 
  the bot won't show the elemental damage message on the target's turn.
- Added a new shop NPC: Vinz Clortho the Keymaster   After being rescued he will sell dungeon keys for seals
- Added dungeon keys to the !keys command
- Added dungeon keys to the shop. Use !shop list dungeonkeys to list, !shop buy dungeonkeys <name> to buy. Need 
  the Dungeon Key merchant in order to see and purchase the keys.
- Added the !dragon list command. Using this will display which dragons have made lairs in the land.
- Added the !dragon hunt command. Once an hour players can use this command to hunt for a dragon's lair and start a battle
  if it's been found. This command can only be done outside of battle.
- Added the !bounty command. It will show the current bounty
- Added the ability for the bot to track average melee and tech damage done in battles
- Added the !damageboard <melee/tech> command. Use it to see a ranking of who's doing the most average damage
- Added the average melee/tech damage to !misc info
- Added missing elemental monsters.
- Added two more TP restoring items
- Added a new augment: EnhanceCrafting.  This augment will increase your crafting success rate by 2
- Added a new augment: EnhanceDragonHunt. This augment will increase the odds of finding a dragon lair by 5% 
- Added a new augment: IncreaseIGGainRate. This augment will increase the amount of IG a player gets at the end of battle.
- Added CandyCorn for monsters to drop during the month of October
- Added a new Enhancement Point skill: DragonHunter. Will increase odds of finding a dragon's lair by 1% per level
- Added items to increase weapon levels past 250.
- Added ClonesCanClone flag for monsters/bosses. If set to true then their shadow clones can make clones themselves (up to 5)
- Added the Message Of the Day (MOTD) for players to see upon logging in
- Added a list of current currencies for players to see upon logging in
- Added the ability for the bot to have dynamic names for certain monster types
- Added breakable objects to battlefields. There's a 25% chance that one will spawn on certain battlefields. Although they are
  technically monsters, they don't get turns and only have 1 HP. Just break them to help boost your style.
- Added a Resting Orb Bonus. For every 1 hour that a player isn't in battle the player will receive +150 orbs to their next
  battle.
- Added a new potion effect: Dragonskin
- Added the ability to sell blueprints and trust items to the store for red orbs
- Added the singing command to the player access control list
- Changed the code for techs and items so that you can use ME as a valid target name to target yourself
- Changed the warmachine boss battle type to no longer spawn additional monsters alongside it
- Changed the boss "Magus" to "Maou_Magus" to stop an exploit with the trust NPC Magus.
- Changed the "TechBonus" augment so that it only applies to non-magic techs
- Changed the code for checking for an item drop so that it's centralized in one spot instead of spread out across multiple.
- Changed Player Access commands so that players must have logged in within the last week in order to be controlled.
- Changed PVP battles so that bot admins can specify a level cap for players to enter under. Use !startbat pvp # to set the cap
- Changed the skill Speed to consume 10-25% of a user's HP based on the skill's level
- Changed portal items so that they cannot be used if Shenron's Wish is on.
- Changed the maximum resist-skill that a player can have in a dungeon to 50, down from 100. This does not include accessories.
- Changed certain boss battles to hopefully give a slightly bigger orb reward
- Changed certain bosses/monsters/summons/npcs to have the ignore elemental message flag
- Changed some modifiers on certain monsters/bosses
- Changed gold chests to remove Big Whoop from them and to read from the black chests for portal items
- Changed ignitions to remove str/def/spd down as people were abusing that
- Changed the technique Torcleaver to not be magic and made its AoE damage and TP cost match the -jaII spells
- Changed the guardian style to be capped at level 5 in dungeons and portals
- Changed the streaks you can use a portal item on to 1-20. Anything higher will block portal usage.
- Changed the elemental weapon to use attack_elemental.txt since they don't technically use staves/wands
- Changed healing/battle items a little bit
- Changed elementals to use different techs based on streaks (a minor change)
- Changed the way the shop displays certain error messages and what it says when you use !shop by itself. 
- Changed the way summons and clones work when summoned outside of a portal battle. Now they are skipped 
  on the round they are summoned on and will only take action on the following round.
- Changed the "Battle open" message to show the current winning/losing battle streak at the end of the line.
- Changed HP healing items to work on a percent amount of a target's max HP rather than a static value.
- Changed portal battles so that the allied notes reward is split by the number of people who enter the battle
- Changed the shop so that the maximum amount play can upgrade a weapon via the shop to is level 250.
- Changed the armor equip command so that players do not need to !unequip armor before !equip armor 
  The bot will automatically remove the old armor before wearing the new one.
- Changed the shop so that shadow portals show up on their own line
- Changed the max amount of portal items players can use per 24 hours to 10 (up from 8)
- Changed the AI slightly to try and prevent NPCs from using techs that will heal monsters [based on Andrio's changes]
- Changed the AI slightly to try and prevent NPCs from using techs that would inflict the same status a monster already has on
- Changed the code for how the bot generates the deathboards. It should be able to find the bot-generated monsters now
- Changed the bot so that if the streak is automatically reset to 0 the next battle will be an AI vs AI battle
- Changed the max amount of enhancement points for HP
- Changed !npc status to be color-coded. Red means kidnapped, maroon means not found yet and green means at the HQ
- Changed code so that +1 accessories, weapons and armor all show up in blue. Legendary weapons and armor will show up in orange.
- Changed code so that Torment reward items (Horadric and crafting) show up in orange in the items list
- Changed the max level of the skill OrbHunter to 30. However, the base cost from 21+ is 2500 per level instead of 250.
- Changed the cost of the Orb Bonus potion effect
- Changed the chance of certain special bosses to occur
- Changed the orb penalty for Spirit of the Hero to be not as much
- Changed many lines in translation.dat to be consistent with equipment and weapon colors
- Changed the minimum AI vs AI payout ratio to .50
- Changed the AI vs AI information to hopefully be a bit easier/faster to read and added the betting commands to it
- Changed the style point counter so that it can decay per turn. This is similar to DMC where the style meter decreases.
- Changed the Battlefield damage to 800 max (up from 500).
- Changed the AI vs AI open betting time to 60 seconds (up from 30).
- Fixed a typo that was preventing ignition augments from working right
- Fixed a typo in !misc info
- Fixed an issue with !view-info and the pokeball summon item
- Fixed an issue with %enemy in a provoke skill description not showing the right name
- Fixed an issue with "Conserve TP" showing up in both status and skill lists.  It should only be in skills now.
- Fixed an issue where a person who was asleep would still get an extra turn occasionally
- Fixed an issue with the DTrigger ignition description
- Fixed an issue with charm not wearing off immediately if the charmer was erased due to multiple wave
- Fixed an issue with berserker NPCs 
- Fixed minor issues with the various damage formulas
- Fixed a potential bug with the monster list
- Fixed a portal battlefield limitation issue that could be exploited
- Fixed the "On the Edge" achievement so that it actually gives the Super Potion item correctly
- Fixed the elemental spell totals in misc info being counted multiple times on AOEs
- Fixed a bug with orb rewards for players who are far under the streak and not using SotH
- Fixed a bug in which fists were being calculated wrong for their damage (being counted twice, basically)
- Fixed a bug in which NPCs who had mechs would try to use them in no-mech battlefield conditions.
- Fixed a bug with en-spells counting towards the elemental spell totals in misc info when they shouldn't have been
- Fixed a bug in which the elemental messages for en-spells were not showing upon melee hits
- Fixed a bug in which npcs and trusts weren't being killed in portals that had no-trust or no-npc set.
- Fixed a bug with AI vs AI battles when NPCs used shadow copy
- Fixed a bug with AI vs AI battles in which if the streak was less than 0 it wouldn't work properly
- Fixed a bug with !flee not counting the number of times fled properly
- Fixed a bug in which provoked NPCs may try to attack dead targets that have been erased due to multiple waves
- Fixed a bug in which player clones would die if they were summoned before a no-trust or no-npc portal battle happened
- Fixed a bug with the enhancement point shop that might prevent certain skills from showing up in the shop
- Fixed a bug that would prevent the wall of flesh from ever being chosen
- Fixed a bug with item damage not calculating properly if the modifier was less than 100%
- Fixed a bug in which the bot was not doing modifiers properly while a player was in a mech
- Fixed a bug with monsters that spawn other monsters after death
- Fixed an exploit that allowed players to get around the melee penalty if the same weapon is used twice in a row
- Removed the elements from NPC weapons
- Removed attack_Aettir.txt, and attack_ChatoyantStaff.txt as they are no longer needed
- Removed the Elder Dragon boss battle type
  
[[[Back to top|ver-3.1#31]]]  
[[Versions List] (<https://github.com/Iyouboushi/mIRC-BattleArena/wiki/versions>)]