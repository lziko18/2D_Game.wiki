### Week 8
By the end of this week we created state machines diagrams of each boss, main character and also some enemies. In addition to that we separated the world into regions and decided each one would prioritize on one of them. My region is the Cathedral and since its a smaller region than the others I will also be implementing state machines for 2 other bosses other than the one I have for my area.
 
### Week 7
During this week we prepared a ERDiagram for the world, bosses, main character and items and how they would be connected to each other. Moreover we designed how the full map would look like and how it is going to be traversed by the player, which path should be the main path and which one would contain boosts to help him by unlocking abilities or items for the main path's boss.

### Week 6
This week we worked on implementing the State Machine for the player and the first Boss. I also worked on creating a save and load system for the game. This is the first prototype since the game will be more complex as we are implementing  more NPC and events. The player can save the game when with one the options on the pause menu, it will saves the player characters x an y position and the name of the level were it is currently. Then the player can access the saved data from the main menu choosing load game.

### Week 5
For this week I continued to implement the health and damage system for all enemy NPC we created. Also during testing we discovered a lot of bugs in the game, most of them were created when one state were called during execution of a different state. This was happening because we handled state changing using a lot of variable and IF statements. So to improve this and simplify the code I created a simple State Machine that would handle state transitions when a specific parameter and change the states or variables when a state is entered or exited. This can be used on player character, other NPC and also for creating cutscene or environment events.

### Week 4
During this week, as we added three different types of enemies in the game so I created a simple health and damage system for the player character to interact with them. It was necessary to created another two states for the player. The first one when the player is hurt, he will not be able to use any of the abilities and will be pushed back, also I added a small period of time when player becomes invincible after taking damage. The second one was the death state, when player health is gone the player can not move or interact with the environment. Each of this states have their own animation as an output for the player.

### Week 3
This week we looked for assets that we can use, we were mostly focused on pixel art style sprites. I learned how to set up proper physics for our game and worked on creating simple movements synchronized with animations such as running, jumping, falling and idle.

### Week 2
This week we decided that 2D Metroidvania genre game to be the topic of our project. We chose to use Godot as a game engine since it is free, simple to use and is mostly used for 2D games.
I spend most of the time this week learning how Godot 2D nodes works and getting more familiar with gdscript.

### Week 1
In the the first week we discussed on the possible topics to do. We came up with two ideas, one was to make a 2D Metroidvania genre game and the second was to make a simple compiler.
We also decided our communication platform to be Discord since we are more familiar with it. We chose Louis as our team leader and for our team we decided to be called "Isekai"