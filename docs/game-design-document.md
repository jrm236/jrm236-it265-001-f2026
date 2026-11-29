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

The players would begin from the main menu and hit a start button that would take them to a selection screen, where the players can decide on which faction they want to use. Once both factions have been selected, the game board loads and a random level is selected, placing down different terrain pieces on the board. Following this, the game enters a placement phase, where players can place down their units along their respective sides of the board. The players can drag and drop their units to their desired location and hit a button to confirm their placements. After both players have placed their units, turn 1 begins with Player 1 going first. Players alternate turns, with them receiving three Action Points that can be spent to activate units. Different unit tiers indicate the cost needed to activate them. Players can select their units, activate them, then move, attack, and use any available abilities. Turns continue up until turn 20, counting who has the most units remaining as the one who wins. The winning player is shown on the screen, and a button can be clicked to take the players back to the main menu.

### Look and Feel

What is the basic look and feel of the game?  What is the visual style?

Mist Marchers uses pixel art as the main visual style. The game itself is based on a dark fantasy setting and, as such, uses many dark colors while keeping any units and other gameplay info relatively bright to remain readable. Units are represented by tokens similar to physical board game pieces. The board itself is a top-down view. The interface is designed to resemble a physical board game, such as unit cards that show the info of a unit and are able to be flipped to show additional info. Available actions and an action timeline are shown on the right-hand side of the screen.

## Gameplay and Mechanics

### Gameplay

During the player turn phases, players can choose multiple actions depending on their available Action Points and Faction Points. Action Points can be used to activate a player's units, allowing them to attack, move, and use a faction's special ability through the use of Faction Points. Faction Points are a non-renewable resource, with players gaining 3 at the start of the match, meaning they can activate their faction's unique ability a total of 3 times in a match. These faction abilities can have different build-defining effects, such as allowing a player to select an owned unit to heal by 1d4 hp, or gaining a bonus to attack if a condition is fulfilled.

#### Game progression

A match progresses through each of these phases:

1. Faction / Unit Selection
2. Player 1 Unit Placement
3. Player 2 Unit Placement
4. Player 1 Turn
5. Player 2 Turn
6. Loop 4 - 5
7. Turn Count hits 20 / Player has no units remaining: End

#### Mission/challenge Structure

The players are faced with the challenge of defeating the opposing player's units while keeping their squad alive. As such, players must make multiple tactical decisions throughout the course of a match, such as who to activate, which positions are the best to be in, whether or not a unit should attack, which enemy should be targeted, or when to use a faction ability. 

#### Puzzle Structure

N/A

#### Objectives

What are the objectives of the game?

#### Play Flow

How does the game flow for the game player?

### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

#### Physics

How does the physical universe work?

#### Movement

#### Objects

How to pick them up and move them?

#### Actions

including whatever switches and buttons, are used, interacting with objects, and what means of communication are used.

#### Combat

If there is combat or even conflict, how is this specifically modeled?

#### Economy

What is the economy of the game? How does it work?

#### Screen Flow

A graphical description of how each screen is related to every other and a description of the purpose of each screen.

### Game Options

What are the options and how do they affect gameplay and mechanics?

Replaying and Saving.

### Replay and Savings

### Cheats and Easter Eggs

## The Story, Setting, and Character

### Story and Narrative

Includes back story, plot elements, game progression, and cut scenes.  Cut scenes descriptions include the actors, the setting, and the storyboard or script.

### Game World

#### General look and feel of the World

#### Areas

including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).

### Characters

Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.

## Levels

### Playing Levels

Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.

### Training level

## Interface

### Visual System

If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?

### Control System

How does the game player control the game?   What are the specific commands?

### Audio, Music, Sound Effects

### Help System

## Artificial Intelligence

### Opponent and Enemy AI

The active opponent that plays against the game player and therefore requires strategic decision making.

### Non-combat and Friendly Characters

### Support AI

Player and Collision Detection, Path-finding.

## Technical

### Target Hardware

### Development Hardware and Software (including game engine)

### Network requirements

## Game Art

Key assets, how they are being developed.  Intended style.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
