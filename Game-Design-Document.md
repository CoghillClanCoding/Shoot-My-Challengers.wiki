<!-- 
Contents of a Game Design Document Template for Any Video Game Development Project
----------------------------------------------------------------------------------

While the game design document template has changed a lot over the years, there are a few 
things that should be in all GDDs. While each GDD is slightly different from the next, they 
typically include the following. 

Executive Summary/Overview – It summarizes the entire game concept, genre, target audience, 
project scope, and game engine. 

Gameplay – Includes things like the objectives, user interface, game progressions, and 
overall style of the game (RPG, First-Person Shooter, Third-Person). 

Game Mechanics – Includes the combat styles, physics, rules, and more of the game world. 

Game Elements – Includes the game story, characters, locations, world building, level design, 
concept art, cut scenes, and more. 

Assets – These include all the 2D and 3D models, music, sound effects, and more. 

Others – Additional things can include the interface, AI system (Artificial Intelligence), 
technical information, and game art. 

While understanding the contents of a game design document is crucial, it’s best to use a 
GDD template to develop your game design document. 


Best Game Design Document Template You Can Use 
----------------------------------------------

Each game design document will be different from the others, but that doesn’t mean you can’t 
use a game design document template to get you started. 

As a game designer or programmer, you probably have a complete understanding of what you want, 
but it’s best to put it in a complete document. This is especially necessary if you’re making 
your first game, whether it’s a complete video game or a game for Android and iOS devices. 

In any case, you can use the following game design document template to get started. Each section 
has a description of what you should and can include in it. Furthermore, the template is numbered 
from the first part of the document to the last. 
-->

# Shoot My Challengers Game Design Document

* ## [Game Overview](GDD-Game-Overview)
* ## [Game Play and Mechanics](GDD-Game-Play-And-Mechanics)

## Setting, Story, and Characters

### Setting

The game is set in a medieval castle's dungeon. The each level of the dungeon can contain the following items,
power-up, and Challengers (NPCs):

* The Hero,
* Challengers,
  - Vampire,
  - Skeleton Warrior,
  - Skeleton Grim Reaper,
  - Skull of Death (Boss),
* Containers (chests of various sizes; larger chests may hold multiple items),
  - Gems,
  - Coins,
  - Power-ups,
    + Healing potions,
    + Gold key (primary weapon ammo),
    + Silver key (secondary weapon ammo), and
    + 5 second Shield,
    + 10 second Shield,
* Decorations,
* Power-ups will also be spawned randomly on each level.

### Story

This game has no story. It simply has a Hero who explores the dungeon, collects items, and fights the Challengers. 
Defeating the Boss allows the Hero to 'teleport' to the next level, or end the game on the final level, or die (thus
ending the game).

### Characters

#### The Hero

This is the player's character. The Hero is the protagonist. The player controls the Hero's movement, collection of items
and power-ups, and combat. 

##### Properties

- *Primary Weapon* - Crossbow that shoots projectiles.
- *Secondary Weapon* - Bombs.
- *Shields* - Give the Hero immunity from damage
- *Health* - The hero starts out at maximum health. Maximum health can be increase by picking up items from containers.

Note on shields: SMC has two types of shields; A short shield and a long shield. The game keeps separate inventory counters
for each. When the player presses a shield button, then SMC uses a long shield. When they are depleted, then SMC uses the
short shield. When both are depleted, then no shields are deployed.

#### Vampire

The Vampire is a stationary Challenger. It's primary purpose is to block the passage of the Hero. Being a solid object, it
will also block other Challengers. 

##### Properties

- *Primary Weapon* - Stare and bite.
- *Health* - The vampire's starting health should be less than that of a bomb's damage.

#### Skeleton Warrior

The Skeleton Warrior is a simple Challenger. When it notices the Hero it moves towards the Hero to attack him.

- *Primary Weapon* - Throwing Knife.
- *Health* - The starting health of the Skeleton Warrior is such that it can withstand being shot by several crossbow projectiles.
However, a single bomb kills the Skeleton Warrior.

#### Skeleton Grim Reaper

The Skeleton Grim Reaper is a medium challenger. 

- *Primary Weapon* - Fire ball.
- *Secondary Weapon* - Scythe. 
- *Health* - The staring health of the Skeleton Warrior is such that it can withstand being shot by many crossbow projectiles, and
it can only be kill at full health by two (2) bombs.

#### Skull of Death

The Skull of Death is a hard challenger.

- *Primary Weapon* - Laser.
- *Secondary Weapon* - Fire blast. 
- *Health* - The starting of this Challenger is fairly high. It should withstand many, many projectile hits, and
many bombs. The  last few levels should have a higher starting health value.

<!--
This section focuses on setting up the game world, narrative, and story. That includes the back story, 
ongoing story, prologue, epilogue, plot elements, game progression, and cut scenes. The cut scenes include 
the description and setting of the script, story-line, storyboard, and actors.

The section also includes a description of the game world and what it looks and feels like. For example, 
if the game is based in the mountains, you would have to explain what each area would look like and how 
it will relate to the rest of the world.

You also have to explain how it connects to each area and what levels it will be used in.

Lastly, you have to write about all the game characters, their back story, appearance, personality, 
characteristics, animations, abilities, and their relation to other characters. At this point, the main 
character should be done first, followed by the characters directly related to the main character.
-->

## Levels

### Level 1

* Challengers
  - 2 Skeleton Warriors
  - 0 Skeleton Grim Reapers
  - 1 Vampire
  - 1 Skull of Death
* Containers
  - 1 Small Chests
    + 1 Short Shield
    + 1 Small Coin
    + 1 Primary Weapon
  - 1 Medium Chests
    + 2 Primary Weapons
    + 1 Small Life Potion
  - 2 Large Chests
    + 5 Primary Weapons
    + 3 Secondary Weapons
    + 2 Large Life Potions
    + 1 Long Shield

The level is laid out in two (2) rooms, Front Room and Back Room. 

The Front Room has 2 Skeleton Warriors, 
1 Vampire, 1 Small Chest, 1 Medium Chest, and 1 Large Chest. The Vampire blocks the doorway between both rooms
so that the player must defeat the Vampire to get to the boss.

The Back room has the Skull of Death and 1 Large Chest. The Skull of Death is at the back of the room and Large Chest
is near the front of the room so that the player can retreat and open the Large Chest if needed.

![](https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/Level-1MockUp.png)

### Levels 2 & 3

These levels are similar in make up to Level 1. Their layout is different, but the Challengers and the Containers are the same.


### Level 4 

* Challengers
  - 6 Skeleton Warriors
  - 1 Skeleton Grim Reapers
  - 2 Vampires
  - 1 Skull of Death
* Containers
  - 3 Small Chests
    + 2 Short Shield
    + 2 Small Coin
    + 2 Primary Weapon
    + 1 Gem
  - 3 Medium Chests
    + 2 Primary Weapons
    + 1 Small Life Potion
    + 1 Large Coin
    + 2 Gems
  - 2 Large Chests
    + 1 Increase Maximum Life
    + 5 Primary Weapons
    + 3 Secondary Weapons
    + 2 Large Life Potions
    + 2 Long Shield


![](https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/Level-4MockUp.png)


### Level 5

* Challengers
  - 12 Skeleton Warriors
  - 2 Skeleton Grim Reapers
  - 4 Vampires
  - 1 Skull of Death
* Containers
  - 8 Small Chests
    + 1 Life Potion
    + 2 Short Shield
    + 2 Small Coin
    + 2 Primary Weapon
    + 1 Gem
  - 4 Medium Chests
    + 2 Primary Weapons
    + 2 Secondary Weapons
    + 1 Small Life Potion
    + 1 Increase Maximum Life
    + 1 Large Coin
    + 2 Gems
  - 4 large Chests
    + 1 Increase Maximum Life
    + 2 Life Potions
    + 10 Primary Weapons
    + 5 Secondary Weapons
    + 3 Large Life Potions
    + 2 Long Shield

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/Level-5MockUp.png]]

<!--
This section focuses on the levels of the game; each level would include a synopsis, introductory material, 
objectives, and details of the level. If it’s a linear game, you would have to physically describe the map 
at each level, the path of the player, and what they will encounter.

In a non-linear game, this section will focus on the level-up system for the player’s character, 
including information on the power-ups, weapon upgrades, and more. It’s best to show this progression 
using a flow chart.

Furthermore, you should also explain how the training level or tutorial will work in this section.
-->

## Game Interface

### Game Control UI

__Fonts__ - The only font used on these screens is Tahoma or equivalent.

__Music__ - Background music: *Eyes of Glory.mp3*. This will play whenever a Game Control UI screen is displayed. No disruption 
of the music's continuity will occur as the player navigates between these screens.

__Sound Effects__ - Button Clicks: *Retro Explosion UI 01.mp3*

#### Start Screen

The player can select whether to play the game, exit the game or view the game credits.

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/StartScreenMockup.png]]

#### Game Over

__Sound Effect__ - Played only once. No looping.
  * Win: *1940_s_Slow_Dance_Sting.mp3*
  * Lose: *Retro Explosion Long 02.mp3*

SMC will display one of two screens depending on whether the player won or lost the game. The only option
on either of these screens is to continue (display the Start Screen).

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/GameEndScreenWinMockUp.png]]

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/GameEndScreenLoseMockUp.png]]

#### Game Credits

When the player clicks on Game Credits from the Start Screen SMC will display this screen. The only option
on either of these screens is to continue (display the Start Screen).

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/GameCreditsMockUp.png]]

### Levels

__Music__ - *Heads Up - The 126ers.mp3*. Each level will play this music, on loop, from tree insertion to tree removal. It may be
paused or volume adjusted by other scenes.

__Sound Effects__ - *Retro Jump StereoUP Simple 01.mp3*. SMC will play this effect when the Hero teleports to enter and exit each level.

### Hero

__Music__ - No music for this character.

__Sound Effects__ 

  * Crossbow (Primary Weapon) - *Retro Weapon Arrow 02.mp3*. Plays when the player triggers the input for this weapon. 
  * Bomb (Secondary Weapon) - 
    - *REtro Impact Metal 05.mp3*. Plays when the player triggers the input for this weapon.
    - *Retro Weapon Bomb 06.mp3*. Plays when the bomb explodes.
  * Death - *572335_jarl_fenrir_dies-irae.mp3*. Plays when Hero dies.

### Vampire

__Music__ - *Retro Instrument - choir bass - C11.mp3*. Plays when the Hero enters the vampire's notice range. No loop.

__Sound Effects__ 

  * *268501_bernuy_vampire-bites.mp3*. Plays when the vampire bites the Hero.
  * *703317_beetlemuse_zamn-scream.mp3*. Plays when Vampire dies.

### Skeleton Warrior

__Music__ - No music for this character.

__Sound Effects__ 

  * *188034_antumdeluge__bones-2.mp3*. Played when the character is walking.
  * *704635__zulfish_monster-dying.mp3*. Played when the character dies.
  * *703708__strangehorizon_thowing_arm_3.mp3*. Played when character throws primary weapon.

### Skeleton Grim Reaper###

__Music__ - *516439__wolfdoctor__ominous-whistling.mp3*. Played when the Hero enters characters 
navigation region. It must tell the background music to lower its volume so that this music is
more dominant. When this character dies, or the Hero leaves the navigation region, then this music 
stops and we must tell the background music to resume normal volume.

__Sound Effects__ 

  * *539927__za-games__fire-burst-slash.mp3*. Played when character uses primary weapon.
  * *706678__sadiquecat__whoosh-bamboo-3.mp3*. Played when character uses secondary weapon.
  * *660111__matrixxx__purge-remastered.mp3*. Played when character dies.

### Skull of Death

__Music__

When the Hero first engages (enters the boss' notice area) the boss, then we tell the background music to
pause and start playing the boss battle music. Even if the Hero leaves the notice area, then the music 
continues playing. It stops only when either the boss dies or the hero dies.

* *507307__matrixxx__the-battle-between-scorpio-and-orion.mp3*. Played for Level 1 boss.
* *510953__theojt_cinematic-battle-song.mp3*. Played for Level 2 boss.
* *676998__snowfightsstudios__fight-music-synth-tense-loop.mp3*. Played for Level 3 boss.
* *352171__sirkoto51__boss-battle-loop-1.mp3*. Played for Level 4 boss.
* *591500__klavo1985__saying-good-bye-before-battle-music-for-war-game-in-vr.mp3*. Played for Level 5 boss.

__Sound Effects__ 

  * *523205__matrixxx__retro-laser-gun-shot.mp3*. Played when character uses primary weapon.
  * *5555519__eminyildirim__mage-fireball-skill.mp3*. Played when character uses secondary weapon.
  * *522572__matrixxx__retro-bomb-explosion.mp3*. Played when Level 1 character dies.
  * *414209__jacksonacademyashmore__death.mp3*. Played when Level 2 character dies.
  * *483693__camauflaged_noob__weird_death.mp3*. Played when Level 3 character dies.
  * *415079__hariietniamh__video-game-death-sound-effect.mp3*. Played when Level 4 character dies.
  * *257796__xtrgamr__flatline.mp3*. Played when Level 5 character dies.

### Chests

__Sound Effects__ - *270316__littlerobotsoundfactory__open_00.mp3*. Plays when a chest opens.

__Animation__ - A animation of the chest opening. Once opened it stays static on the last image of the animation.



### Items

__Sound Effects__

* *444918__matrixxx__ping.mp3*. Played when Hero picks up a coin.
* *481151__matrixxx__cow-bells-01.mp3*. Played when the Hero picks up a gem.
* *523651__matrixxx__powerup-05.mp3*. Played when the Hero picks up a Life Potion.
* *523649__matrixxx_powerup-07.mp3*. Played when the Hero picks up a Maximum Life Potion.

### Power-ups

__Sound Effects__

* *396331__nioczkus__1911-reload.mp3*. Played when the Hero picks up a Primary Weapon reload.
* *500294__bratish__shotgun-reload.mp3*. Played when the Hero picks up a Secondary Weapon reload.
* *523753__matrixxx__new-skill-01.mp3*. Played when the Hero picks up a Short Shield.
* *523745__matrixxx__armor-02.mp3*. Played when the Hero picks up a Long Shield.


<!--
The game interface is what the player will see on their screen in different cases. The visual system of 
any game may include a HUD – you’ll have to explain what the HUD will show, where it will be placed, and 
what the fonts, icons, and animations will be like.

You’ll also have to explain what menus will be shown in different cases and what the camera model and 
angles will be like.

Furthermore, you would have to explain the control system of the game. This includes information on how 
the player will control the game, what commands there will be, and how the buttons will work.

Lastly, it’s crucial to list all the audio, music, and sound effects that will be included. Also, if 
there is a help system, you’ll have to explain how it will assist the player.
-->

## AI

<!--
The AI of the game is how the NPCs react and act in different cases. You have to explain how the opponent 
and enemy AI reacts in different cases to provide a more realistic approach.

Furthermore, you have to set up the AI system for friendly and other non-combat characters, including 
animals, plants, and other systems.

Lastly, you have to explain the programming for the supporting AI – this is used for path-finding, player 
detection, collision detection, hit detection, and more.
-->

## Technical Aspects

<!--
The second-last part of your game design document will detail the technical aspects of the game. This 
isn’t necessarily about the game itself but aims to explain the technical requirements of the game for 
the player base.

The following are some of the technical aspects you should focus on explaining.
-->

### Target Hardware

<!-- 
This part focuses on the overall game requirements. You have to explain what kind of hardware the game 
is targeted towards. It’s best to list down the minimal requirements and the recommended requirements. 
The requirements should include the estimated game size and compatibility information.
-->

### Game Engine

<!-- 
If the game is based on a new game engine, you have to explain how the game engine was developed and 
what hardware and software were used.
-->

### Network Requirements

<!-- 
This part explains the overall network/internet requirements, especially if the game has a multiplayer component.
-->

## Game Art

### Graphics

#### Hero

*__Idle__*
No animation. 

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero.png]]

*__Walking__*

South 

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero_walk_south.gif]]

West

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero_walk_west.gif]]

North

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero_walk_north.gif]]

East

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero_walk_east.gif]]


*__Combat__*
Primary Weapon

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/hero_p_weapon.png]]

Secondary Weapon 

*__Animation__* - SMC will animate a lit fuse on the bomb. 

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/bomb.png]]


#### Vampire

*__Idle__*
Vampire's idle animation is controlled by a AnimationPlayer attached to the Sprite2D.

*__Walking__*
None.

*__Combat__*
None.

#### Skeleton Warrior

*__Idle__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_idle.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_idle.gif]]

*__Walking__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_walk.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_walk.gif]]

*__Combat__*

Primary Weapon

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/knife.png]]

Secondary Weapon

None.

#### Skeleton Grim Reaper

*__Idle__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_gr_idle.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_gr_idle.gif]]

*__Walking__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_gr_walk.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skeleton_gr_walk.gif]]

*__Combat__*

Primary

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/fireball1.gif]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/explosion1.gif]]

Secondary

SMC will animate this weapon's actions

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/scythe.gif]]

#### Skull of Death

__Idle__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skull_idle.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skull_idle.gif]]

*__Walking__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/skull_walk.png]]


#### Large Chest/Medium Chest

*__Idle__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/chest_1-closed.png]]

*__Animation__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/chest_1x5.gif]]

#### Small Chest

*__Idle__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/chest_2-closed.png]]

*__Animation__*

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/chest_2.gif]]

#### Increase Maximum Health
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/maximum_life_potion.png]]

#### Gem
SMC sets the gem image randomly when it is instantiated.

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/gem4.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/gem6.png]]
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/gem12.png]]

#### Coin
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/coin.gif]]

#### Extra life Points
[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/health_extra_life_points_potion.png]]

#### Primary Weapon Refill
*__Animation__* - SMC will cause the gem in the image to rotate.

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/health_extra_life_points_potion.png]]

#### Secondary Weapons Refill
*__Animation__* - SMC will use an AnimationPlayer to make this graphic bob up and down

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/bomb.png]]

### Short Shield Refill
*__#Animation__* - SMC will use an AnimationPlayer to make this graphic bob up and down

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/short_shield.png]]

#### Long Shield Refill
*__Animation__* - SMC will use an AnimationPlayer to make this graphic bob up and down

[[https://github.com/CoghillClanCoding/Shoot-My-Challengers/blob/wiki/documentation/images/long_shield.png]]

### Music

### Sound Effects

<!-- 
The last section of your game design document detail the game art and models being used. This includes 
all the key assets of the game, including character models, buildings, objects, environments, and more.

It’s crucial to explain how each model is being developed, who’s developing it, whether you’re outsourcing 
it, and how many assets there are in total. You also have to give an idea of the intended style for each asset.

It’s best to attach multiple screenshots of assets that have been prepared or are in the process of being 
developed to provide an idea of what’s to come.

This section serves as a benchmark for development and also a base that helps modify any assets if the need comes.
-->

