## Short Description
Shoot My Challengers (SMC) is 2D, top down, 3rd-person shooter. SMC is designed for development on the Godot 4 game engine.

<!-- 
Every game design document starts with a title page for the sake of formalities. The title page has 
the game name, along with the game idea in a subtitle or high-concept sentence.

At times, when the game name isn’t fully determined, some potential game names are written. 
However, the title should be singular, and in this case, the title is the name of the project.

You can have a name for the game development project, such as ‘Project Shooter.’ The project name 
will serve as the game design document’s title until you finalize the game name.
-->

## Game Overview

Shoot My Challengers (SMC) is a demonstration of writing a simplistic 2D game using formal game development methods. 
This document is the first step in the formal methods. Others include Project Plan, Game Architecture Document, Game Implementation Document,
System Test Plan, Alpha Test Plan, Beta Test Plan, Game Development Notes, Project Notes, Release Notes, Standards and Conventions, and the GitHub repository to which this GDD
is attached.

We use Godot 4 for the game engine. Therefore, this document will use references to Godot 4 components.

The game is set in a medieval dungeon. The main player character (Hero) explores the dungeon, encounters challengers, defeats challengers, increases the score, collects items and power-ups. The whole goal is to kill enemies, collect items, and defeat all the level bosses.

The game has multiple levels (5 at this time). Each level has a 'boss'. Player must defeat the boss before moving to the next level.
Player collects items and power-ups by moving to their location and colliding with them. 

Winning the game is simply killing the boss on the last level. If the Hero dies, then the player loses.

The visual style is that of a retro 8-bit game. While the graphics are more refined than 8-bits, the overall feel of the game is retro.

### Intended Audience

* Experienced Game Players
* Game Developers at any level
* Graphics Artists
* Story Writers

<!-- 
The game overview is often the second part of the GDD that summarizes the entire project and game idea. 
Different games tend to have varying game overviews, depending on the idea of the game. For example, 
if it’s a sequel to an existing game, the game overview would include what the upcoming game would entail.

In any case, the game overview starts with the game concept, detailing the ultimate goal of the game and 
the inspiration for it. After that, you have to explain the genre of the game, for example, if it’s 
a sports game, shooter game, SF game, or any other genre.

After that, you briefly describe the target audience of the game. You can either list the potential 
age group or a specific set of gamers.

It’s also crucial to include the game flow summary that details how the player will progress through 
the game. This includes the framing interface and the entire game itself.

Lastly, you have to briefly describe the look and feel of the game by detailing the visual art style, 
background setting, and backdrop.
-->
