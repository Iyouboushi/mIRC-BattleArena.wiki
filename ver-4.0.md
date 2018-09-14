***
### 4.0  
***
  
**Note: This is the current beta version, so it'll have constant changes/additions.**

- Added a new system flag for showing a message when players level up via buying stats in the shop. It is FALSE by default. To toggle it a bot admin needs to use !toggle ShowPlayerLevelUpMsg
- Added a new system flag: TechCurrency=orbs/coins.  If set to coins it will use Kill Coins rather than red orbs to purchase techs. Bot admins can toggle it using !toggle Tech Currency  -- Coins are default
- Added a new system flag: SkillCurrency=orbs/coins.  If set to coins it will use Kill Coins rather than red orbs to purchase skills. Bot admins can toggle it using !toggle Skill Currency -- Coins are default
- Added a new system flag: EnableEnmity=true/false  When true it will use the enmity targeting system
- Added a new bot admin command: !toggle enmity   Use this to toggle it on and off.
- Added the missing augments and reforged +1 armor
- Added the !portal dropcheck command [thanks to Pentium320]
- Added the !monster strength command. This will give you an idea on how soon a besieged battle will begin.
- Added the !deathboard players command.  This will generate the top players who have died the most in the game.
- Added the !killboard command. This will generate the top monster killers in the game.
- Added the !enmity command. This will show who has the highest enmity and is being targeted by monsters.
- Added a MaxTormentLevel flag in [info] for monsters and bosses. Set to 0 it means the monster won't show up in torments, leaving it empty/null will allow the monster to show up on any level of torment.
- Added a MinTormentLevel flag in [info] for monsters and bosses. Leaving it empty means the minimum will be 1.
- Added an IgnoreTorment flag for monsters. If set to true then the monster will be ignored for torment.
- Added an IgnoreTP flag. If set to true monsters and npcs won't gain any TP when the bot boosts the level
- Added a new currency: Kill Coins. These accumulate when players kill monsters and finish battles.
- Added a new player command: !kill coins  -- This will show the player how many kill coins he/she has
- Added the ability for monsters and npcs to go multiple times on a turn. In [Info] put ActionsPerTurn=# where # is the number of times the monster/npc can go before moving onto the next person's turn
- Added a new battle type: Besieged. This is a rare battle event where an army of five squadrons of monsters will attack the Allied Forces HQ. It is not recommended to take on this army alone as losing has dire consequences.
- Added a new item type: GainSkill.  These items will teach players new skills that cannot be bought.
- Added a new monster/npc skill: CompleteWeaknessShift.  If set to 1 in [skills] the user will randomize weaknesses and resistances to various status effects, weapon types, and elements on EVERY TURN the user gets.
- Added a new active skill: Desynth.  This skill will break down crafted items back into one of each of their ingredients. This skill can only be learned once Alchemy has been learned.
- Added a new active skill: CriticalFocus. This skill will increase the critical hit chance to 100% on the next attack.
- Added a new active skill: ShieldFocus. This skill will make your shield block 100% of the next attack if the attack can be blocked. A shield must be equipped in order to use this skill.
- Added a new active skill: Barrage. This skill will make your next melee attack done with a ranged weapon (bow, gun or rifle) do +3 more hits than it would normally. The skill only takes effect when damage is done with a ranged weapon.
- Added a new active skill: DoubleCast. This skill will make your next spell do +1 more hit than it would normally. This skill cannot be purchased and must be learned.
- Added a new active skill: Invigorate. This skill will instantly restore 200 TP and will not consume your turn. This skill cannot be purchased and must be learned.
- Added a new active skill: ThrillOfBattle. This skill will instantly restore 600 HP and will not consume your turn. As an added bonus, if you hit max HP while using this skill you will gain +100 HP over your max HP limit.
- Added a new active skill: Duality. This skill will cause your next non-spell/single target technique to do +1 more hit. This skill cannot be purchased and must be learned.
- Added a new active skill: ThinAir. This skill will cause your next magic spell to consume 0 TP upon use. This skill cannot be purchased and must be learned.
- Added a new active skill: LucidDreaming. This skill will instantly cut your current enmity in half. This skill cannot be purchased and must be learned.
- Added a new active skill: SoftBlows. This skill will cause your next attack to not increase enmity. This skill cannot be purchased and must be learned.
- Added a new passive skill: DieHard. This skill will give a % of a chance to survive a blow that would otherwise result in death.  This is an enhancement skill. The chance to survive is skill level %.  Upon surviving you will get the same % back in HP.
- Added a new passive skill: Connoisseur. This skill will give a +5 bonus to food items that add to str, def, int or spd
- Added a new passive skill: SwiftCast. This skill will increase spell damage by 10%.   This skill cannot be purchased and must be learned.
- Added a new passive skill: Tensai. This skill will increase the rate that techs level up when being used. It will be 5x instead of 1x. This skill cannot be purchased and must be learned.
- Added an enmity targeting system option to the game. When this is on the amount of damage that players do to monsters will help determine which player the monsters target.
- Added a new battle type: Cosmic.  Use CosmicOrbs to enter the Cosmic Battles. This battle type rewards winners with OdinMarks
- Added the mythic weapon that players can forge and upgrade using OdinMarks.  Use !mythic in-game to see all the commands.
- Added Allied Forces shop to the game. Use !shop list AlliedForces to see the services provided.
- Added a key file. Do not modify or remove this file or the bot will not work correctly. 
- Added Treasure Goblins to the game. Upon killing one in a non cosmic/non torment battle there is a 25% chance that it will  open a portal to the Gobbie Treasure Vault dungeon. This is the only way to access that dungeon.
- Added new dungeons
- Added the ability for ignitions to be upgradeable. In the shop just purchase the ignition again.  Each ignition can be purchased (that is, upgraded) up to 10 times. Each time adds .10 to the stat multiplier. The cost is base black orbs * level upgrading to.
- Added daily login rewards.  Every time a player logs in they will recieve a certain amount of an item based on a lst file.
- Added a bonus to red orbs and killcoins to players for the first 24 hours of their character.  New characters will receive a 25% bonus to red orbs and a 50% bonus to killcoins in the first 24 hours.
- Added a new song.
- Added a new style: HighRoller.  This style will allow players to use !cardshark trading-cardname target to unleash the power of the trading card (i.e. use a monster's techniques. The technique chosen is random). This style will also let you use !Gamble without equipping it and for 200 orbs instead of 1000. This style also increases damage done with Ranged weapons at level 5. The higher the style's level the higher rarity of cards you can use with Card Shark.
- Added a new style: TreasureHunter. This style will enhance dagger usage, increase player's chances of receiving spoils,  enhance stealing chance and give players access to !TrickAttack and !SneakAttack. Trick Attack and Sneak Attack both give a guarantee to critical hit as long as the player has the most and least amount of enmity respectively.
- Added new trading cards
- Added the ability for monsters, bosses and NPCs to have rotations. These are set blueprints on how they will react each battle. The information on how to set it up is in new_npc.char, new_mon.char and new_boss.char at the bottom of the file. Or see the MetalSlime and BlueSlime files for an example.
- Added the ability for dungeons to have a Max Player limit.  The dungeon will automatically start if the max number is met. In [Info] put MaxPlayers=#   If # is null or 0 then there is no max.
- Changed the minimum shop level for players who are 100+.
- Changed the way multi-hit melee attacks are displayed
- Changed the way multi-hits are calculated
- Changed the amount of style points needed to achieve different ranks. It is harder on higher battle levels now.
- Changed the skill and technique shops to be able to use Kill Coins as their currency to purchase. 
- Changed SpawnAfterDeath to allow multiple things to spawn 
- Changed AI vs AI battles so that the battle will end in a draw after 50 turns.
- Changed active skills so that most of them have to be equipped in order to use in battle. There can only be 5 active skills equipped at a time now. Use !skills equip skillname to equip or !skills remove skillname to remove.
- Changed dungeons so that they can all be entered alone but they have a recommended party size.
- Changed dungeons so that if a player enters alone or below the party size trusts and summons can be used.
- Changed the "food" type items so that more than one stat can be affected. Just put a . between the stats, like str.def.int It is recommended not to use TP or HP in the stat list for multiple stats though due to issues that would arise.
- Changed the !hp, !tp, and !ig commands so that they can be used on other players. Note that they cannot be used on monsters or npcs.
- Changed Trickster so that it no longer affects the stealing chance. This has been moved to the TreasureHunter style instead.
- Changed !view-help skill so that it will show the style skills if a player tries to view them.

- Fixed a bug where the elite/super elite flags were not being added correctly to dragon hunt dragons
- Fixed a bug where water dragons were not spawning
- Fixed a bug where IgnoreGuardian was not working
- Fixed a bug where auto-regen would not work right with ignitions
- Fixed a bug where the strenght stat of monsters was not being adjusted properly upon monster spawn/copying.
- Fixed a bug where new characters who don't set their passwords immediately would be unable to log in again.
- Fixed an issue where +portal usages weren't actually working correctly
- Fixed an issue with alchemy [thanks to Pentium320]
- Fixed an issue with +stat items [thanks to Pentium320]
- Fixed an issue with certain items being shown under the wrong currencies [thanks to Pentium320]

- Removed !toggle damage formula  -- The old formulas are still in the bot but I want to focus on one formula for players moving forward.
  
[[[Back to top|ver-4.0#40]]]  
[[[Versions List|versions#version-4-updates]]]