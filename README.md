# EMD Refined and EMD Rebalanced

**Version v1.0** · [Download](../../releases) · [Report a problem](../../issues/new/choose) · [Known issues](KNOWN_ISSUES.md)

Two unofficial patches for the US version of Etrian Mystery Dungeon (Nintendo 3DS). One download holds both, and you use one or the other.

- **EMD Refined** fixes bugs of the original game, corrects wrong descriptions and gives your party better behavior, adapted from Etrian Mystery Dungeon 2. It keeps the original balance.
- **EMD Rebalanced** has everything in Refined, plus balance improvements based on Etrian Mystery Dungeon 2.

**v1.0 has only been tested in an emulator so far. An earlier test build of Refined starts and runs on a real New 3DS.** Please back up your save first. Reports are very welcome.

## Screenshots

<p align="center"><img src="images/1_title.png" width="99%" alt="The title screens of Refined v1.0 and Rebalanced v1.0 side by side, with the name of each patch under the logo"></p>

<p align="center">
<img src="images/2_corridor.png" width="49%" alt="A Runemaster hits a monster past the leader in a corridor">
<img src="images/3_attack_order.png" width="49%" alt="Attack Order raises the attack of the whole party">
<img src="images/4_provoke.png" width="49%" alt="A Protector uses Provoke next to the party">
<img src="images/5_skill_menu.png" width="49%" alt="The skill menu: Attack Order at level 4 lasts 12 turns">
</p>

Picture 1 shows both patches. Pictures 2, 3 and 5 show Rebalanced, and picture 4 shows Refined.

## Which one should I choose?

- **Refined** if you want the original game with its bugs fixed and a party that acts more sensibly.
- **Rebalanced** if you also want weaker skills and weapons improved, mostly with numbers from the sequel.

## In both patches

### Bugs of the original game we fixed

- The item-drop bonus of Holy Gift, Mountain BBQ and Contre-filet did nothing. Now Holy Gift and Mountain BBQ multiply the drop chance by six, as the game's own data says, and Contre-filet doubles it. The member who beats the monster must have the bonus.
- Using Fire, Freeze or Shock Arms again while it was active left its attack bonus on for good
- Curing a slow, or removing a haste, could leave a character's speed changed
- Saying no to an ally's prompt left them facing the wrong way, so their next skill could miss
- After you said no to an ally's prompt, they stood still instead of making their normal move
- A confused leader's orders also reached the enemies
- With a lot of gear in storage, some of it was missing from the guild's equipment list
- A character could take a second step into a tile that was no longer free, for example on double speed
- Diversion, Amber Lure and similar skills could leave monsters outside the map when there wasn't enough room

### What the party does differently

- Allies choose skills class by class, mostly with the sequel's settings, and care more about weaknesses
- Front-line and back-line members take their places, and trade places in corridors when it helps
- Casters keep their distance, and allies can shoot past the leader at the enemy the leader is fighting
- Back-line members ignore enemies you can't see on the screen, unless they were told to Split Up
- Allies step on Amber Tiles and pick up items right next to them, and only the best gatherer steps on a gathering spot
- Allies wait for a helpless friend, and can step past a paralyzed leader
- Outside fights, a Medic with Refresh or a Dancer with Refresh Waltz cures poison

### Also

- About 160 corrections to skill, item and other descriptions
- The faster processor mode of the New 3DS is turned on
- The title screen shows which patch is running: its name is under the logo, and the version is on the lower screen

## Only in Rebalanced

- Sovereign: Attack, Guard, Prevent and Protect Order last 10 to 15 turns (was 5 to 12)
- Sovereign: the chance that these orders also reach the Sovereign grows with the skill level, from 66% to 100% (was always 50%)
- Gunner and Runemaster: 19 skills have the sequel's TP costs. Most are cheaper, and a few middle levels cost 1 to 6 more. At level 10, Rifle Shot costs 14 (was 21) and Blizzard Rune 23 (was 32).
- Guns have about 15% more attack. The best one has 173 (was 150).
- DOEs take full damage from untyped attacks (was 1%). They must still have an ailment or bind first.
- DOEs bigger than one tile need one ailment or bind before attacks hurt them (was two)
- Nether Dust thrown at a monster works as in the sequel: if the monster is beaten within the next few turns, it drops all its materials
- Skill descriptions show the new turns and TP costs

## What you need

- Your own copy of the US game. The game isn't included, so please don't ask for it or link to it here.
- A Windows 10 or 11 PC to run the patcher
- A 3DS or 2DS with Luma3DS, or the Azahar emulator

[Download the patch](../../releases) and follow the steps in its `README.txt`. The patcher makes a Luma3DS folder, an Azahar folder or a CIA for your own console.

## Found a problem?

**[Report it here](../../issues/new/choose)**. Please check [Known issues](KNOWN_ISSUES.md) first, and say which patch you use, the dungeon, the floor and what happened just before it.

## How it was made

The code changes, bug fixes and corrected texts were made by an AI (Claude), working from the code and data of both games. The project lead directed the work and made the decisions about what to change.

## Credits

- fenlir: project lead
- Claude (AI by Anthropic): code changes, bug fixes and corrected texts

Free, unofficial and not connected with ATLUS, SEGA, Spike Chunsoft or Nintendo.
