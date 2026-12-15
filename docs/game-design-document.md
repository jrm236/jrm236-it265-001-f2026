# Game Design Document

>**Game Design Document Outline**

*A game design document is a blueprint from which a game is to be built.  As such, every single detail necessary to build the game should be addressed.  The larger the team and the longer the design and development cycle, the more critical is the need.  For your purpose, the intent is to capture as much as possible of your design.  I want you to think big…bigger than what you are able to develop.  I also want you to be clear about what the software delivers and what the design entails.  My recommendation is that you define the ultimate game and then clarify what it is that you have developed.  If you are finding it too difficult to do that, you may produce too documents.*

## Overview

### Game Concept

Mist Marchers is a competitive two-player tactics strategy game where players command small squads of three units on a 6x6 grid. Each player selects a unique faction and uses units of Tiers 1, 2, and 3 from that faction. Players must manage a limited amount of Action Points each turn to decide which units to activate for the turn, where to move them, and who to attack. Each faction also has different strengths, unit passives, and a limited special ability that gives it a unique playstyle. The end objective is to eliminate all three enemy units within the time limit.

### Genre

- Turn-Based Strategy RPG

### Target Audience

The target audience for this game is players who enjoy tactical games, tabletop strategy games, and turn-based RPGs but may want a shorter and more condensed experience. Players who are familiar with games such as Final Fantasy Tactics, Warhammer 40k, and D&D may recognize many similar concepts within Mist Marchers.

### Game Flow Summary

How does the player move through the game. Both through framing interface and the game itself.

The players would begin from the main menu and see two dropdown boxes that dictate which factions each player can select. Once both factions have been selected and the Play button has been selected, the game board loads and a random level is selected, placing down different terrain pieces on the board. Following this, the game enters a placement phase, where players can place down their units along their respective sides of the board. The players can drag and drop their units to their desired location and hit a button to confirm their placements. After both players have placed their units, turn 1 begins with Player 1 going first. Players alternate turns, with them receiving three Action Points that can be spent to activate units. Different unit tiers indicate the cost needed to activate them. Players can select their units, activate them, then move, attack, and use any available abilities. Turns continue until one player has no units remaining. The winning player is shown on the screen, and a button can be clicked to take the players back to the main menu.

### Look and Feel

What is the basic look and feel of the game?  What is the visual style?

Mist Marchers uses pixel art as the main visual style. The game itself is based on a dark fantasy setting and, as such, uses many dark colors while keeping any units and other gameplay info relatively bright to remain readable. Units are represented by tokens similar to physical board game pieces. The board itself is a top-down view. The interface is designed to resemble a physical board game, such as unit cards that show the info of a unit and are able to be flipped to show additional info. Available actions and an action timeline are shown on the right-hand side of the screen.

## Gameplay and Mechanics

### Gameplay

During the player turn phases, players can choose multiple actions depending on their available Action Points and Faction Points. Action Points can be used to activate a player's units, allowing them to attack, move, and use a faction's special ability through the use of Faction Points. Faction Points are a non-renewable resource, with players gaining three at the start of the match, meaning they can activate their faction's unique ability a total of three times in a match. These faction abilities can have different build-defining effects, such as allowing a player to select an owned unit to heal by 1d4 hp, or gaining a bonus to attack if a condition is fulfilled.

#### Game progression

A match progresses through each of these phases:

1. Faction / Unit Selection
2. Player 1 Unit Placement
3. Player 2 Unit Placement
4. Player 1 Turn
5. Player 2 Turn
6. Loop 4 - 5
7. Player has no units remaining: End

#### Mission/challenge Structure

N/A

#### Puzzle Structure

N/A

#### Objectives

What are the objectives of the game?

The players are faced with the objective of defeating the opposing player's units while keeping their squad alive. As such, players must make multiple tactical decisions throughout the course of a match, such as who to activate, which positions are the best to be in, whether or not a unit should attack, which enemy should be targeted, or when to use a faction ability. 

#### Play Flow

How does the game flow for the game player?

1. At the beginning of a turn, a player receives three action points.
2. The player can select any of their units and see their stats.
3. Selecting a unit will cause additional actions to appear on the screen, such as Move or Attack.
4. The player can select any of these actions and move/select accordingly, spending action points automatically.
5. A unit that has been activated through the prior action can move then attack, with attacking ending the activation automatically.
6. A unit may be activated multiple times during the same turn if enough action points are remaining.
7. The player may end the turn manually after completing their desired actions.
8. The other player then receives three action points, and their turn begins.

### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

#### Physics

N/A

#### Movement

Movement is orthogonal across the 6x6 grid. Units can move up, down, left, and right, but they can't move diagonally. Each unit has a movement stat on their info card that determines how many spaces they can move during an action. Units can't pass through a cell that already contains a unit or terrain piece. When the movement action is selected, all available spaces are highlighted around the selected unit. The player can drag and drop the unit they want to move to any of these available squares, with it spending action points once moved.

#### Objects

How to pick them up and move them?

In Mist Marchers, the main interactable "objects" are unit tokens, info cards, and action buttons. During the placement phase, each player's available units are shown at the bottom of the screen, with the players being able to drag and drop the units to their desired spawn locations. In a main turn, the player similarly can drag and drop a unit to move them to a desired square. Other than that, units and buttons can be interacted with / selected by clicking.

#### Actions

including whatever switches and buttons, are used, interacting with objects, and what means of communication are used.

- Select Unit

The player selects a unit by clicking on it. Doing so will show any info about the selected unit and the available actions.

- Move

Hitting the move button will display valid squares the unit can move to. The player can drag and drop the unit to any of these squares to move it.

- Attack

Selecting the attack button will similarly cause the valid squares to attack to appear. The cursor also changes to a sword, and the player can select any enemy unit within the range of the attacking unit to damage them.

- Faction Ability

Selecting the faction ability button will also highlight all valid spaces that can be selected depending on the ability. 

- Additional Info

On the unit info card is a button that allows the player to flip the card, allowing them to see additional info about the unit such as the faction they belong to or their passives/abilities they have.

- End Turn

Hitting the end turn button will pass the current player's turn to the next player.

#### Combat

If there is combat or even conflict, how is this specifically modeled?

Combat is facilitated through dice rolls. When an attack is performed by any unit, the attacker must roll a six-sided die. To successfully hit a target, the roll must be greater than the target's Armor Value, which is notated on their card and can be influenced by passives. If an attack hits, the attacker can roll its damage dice, which are also notated on their unit info card. When a unit reaches 0 HP, it is counted as dead and is removed from play.

An example of this is:

1. Unit 1 (Attacker): Rolls 4
2. Unit 2 (Defender): Armor Value = 3
3. 4 > 3
4. Unit 2 can take damage from Unit 1
5. Unit 1 (Attacker): Damage Dice = 1d4 + 1
6. Unit 1 (Attacker): Rolls 5
7. Unit 2 takes 5 damage from Unit 1

Alongside this, each unit has a notated Attack Range stat. Range is calculated by using the distance of squares from the unit. Melee units generally have a range of 1, meaning they can only attack adjacent units, while some other units have a range of 2, meaning they can attack from a distance. Attack Range and subsequently accuracy can be affected by terrain pieces placed on the board before a game begins. Terrain pieces generally have the effect of not being able to be passed through, but some terrain pieces function as "cover," reducing or nullifying the damage of ranged attacks dealt through them.

#### Economy

The main economy of this game is through allocating Action and Faction Points every turn. Players must decide on which unit to activate each turn, or whether or not an ability should be activated. Alongside this is an action economy with how the different units can be activated. Units are able to be activated depending on their Tier, meaning that Tier 3 units can be activated once, as they cost three action points, while Tier 1 units can be activated three times in a turn since they cost one. This adds depth to the action economy side of the game as players must decide if they want to activate their Tier 1 unit multiple times or activate their stronger units for a potential advantage.

#### Screen Flow

A graphical description of how each screen is related to every other and a description of the purpose of each screen.

Main Menu / Faction Selection Screen --> Game Board Appears --> Player 1 Placement --> Player 2 Placement --> Match Begins --> Gameplay --> Game Ends --> Main Menu

- Faction Selection

In this screen, each player will be able to select their faction and units. Once both players have selected their units, they can hit a button to confirm selection and move to the main game area.

- Game Area

The game area is where the main gameplay loop occurs. The players can place down, move, and attack on this screen until the game has hit its ending condition.
  
- Game End

This screen will simply show who won the match and show a button to go back to the main menu to reset the game.

### Game Options

What are the options and how do they affect gameplay and mechanics?

The basic options include a return to main menu button and toggling the visibility of the combat log.

### Replay and Savings

N/A

### Cheats and Easter Eggs

N/A

## The Story, Setting, and Character

### Story and Narrative

Mist Marchers takes place in a world affected by a mysterious mist. The mist has spread into many of the inhabited regions of the world, transforming people and any other living creatures within it into altered and more beast-like forms. Different factions enter these zones covered in mist for their own reasons. Some factions seek power, while others attempt to control the corruption caused by it. The factions that the players control within the game are representative of the different factions that may encounter one another within these mist zones.

### Game World

#### General look and feel of the World

The world uses a dark-fantasy visual style that is influenced by many medieval fantasy elements. Additional visual influence comes from other media such as the 40k and Bloodborne universes.

#### Areas

including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).

Battles occur on a 6x6 grid that represents the different zones that the mist may be covering, such as forests, mountains, and rivers.

### Characters

Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.

The characters within the game are the different units that come from the factions. Each faction has a unique identity, with the Tier 3 unit representing a capstone unit of a faction, being someone who would have some sort of status within the faction.

For example, the currently available factions are: The Fungal Crusaders, Demonic Horde, and Carrion Crows. The Tier 3 unit of the Fungal Crusaders is named The Paladin of Mushrooms and is effectively a knight of the crusaders whose spores have fully integrated themselves into the fungal hivemind, giving them full control over the resistant power of the spores to resist the effects of the mist while being able to more effectively lead other units of the Crusaders. On the other hand, the Tier 3 unit of the Carrion Crows named the Crow Executioner functions as the bodyguard of the other units within the faction, which are different researchers who are exploring the mist to study it.

## Levels

### Playing Levels

Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.

### Training level

N/A

## Interface

### Visual System

If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?

The HUD should display the unit information card, available actions for the unit, the action timeline, current action points, and the faction points for both players.

### Control System

How does the game player control the game? What are the specific commands?

The game is mainly controlled through the action buttons and end turn button. In detail, there are the move, attack, faction ability, and end turn buttons. 

### Audio, Music, Sound Effects

N/A

### Help System

Currently, the design relies on visual feedback such as highlighting valid squares the player can interact with depending on the action. Other than that, the units also include different icons that indicate what the stat means, such as a heart next to the HP stat or a shield next to the Armor stat.

## Artificial Intelligence

### Opponent and Enemy AI

The active opponent that plays against the game player and therefore requires strategic decision making.

### Non-combat and Friendly Characters

N/A

### Support AI

N/A

## Technical

### Target Hardware

The game is designed to be playable on PC and uses the mouse to facilitate actions.

### Development Hardware and Software (including game engine)

The engine that I am using to make this game is the Unity Engine. Alongside this, I am using other creative tools like Aseprite and Photoshop to create the different assets for the game.

### Network requirements

N/A

## Game Art

Key assets, how they are being developed.  Intended style.

The game uses pixel art for it units, ui, icons, terrain, etc. The game was generally designed to resemble a combination of digital tactics RPGs and a physical tabletop game board. Theme-wise it was inspired by dark fantasy imagery from other games.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
