## Narrative structure 

Pac-Man doesn't have a traditional narrative with a detailed background storyline like many modern video games. Instead, it focuses on straightforward, arcade-style gameplay. However, there is a loose backstory that provides context for the game's mechanics:

In Pac-Man, players control the titular character, a cheerful, yellow, circular creature with a voracious appetite. The game is set in a maze filled with small dots, representing Pac-Man's food. The objective is to guide Pac-Man through the maze while eating all the dots to complete each level.

However, the maze is also inhabited by colorful ghosts known as Blinky, Pinky, Inky, and Clyde, who are out to stop Pac-Man. If Pac-Man collides with a ghost, he loses a life. The player must use strategy and quick reflexes to avoid the ghosts and clear the maze.

The game's simplicity and lack of a detailed storyline contribute to its universal appeal and accessibility. Players of all ages and backgrounds can enjoy Pac-Man's fast-paced gameplay without the need for complex narrative elements.

## Analysis of each level

### Difficulty 

In Pac-Man, the difficulty of each level gradually increases as the player progresses through the game. Here's an analysis of how difficulty ramps up in each level:

* **Maze Complexity:** As players advance, the maze layouts become more intricate and labyrinthine, with narrower corridors and more dead ends. This makes it increasingly challenging for Pac-Man to navigate through the maze efficiently while avoiding ghosts.

*  **Ghost Behavior:** The behavior of the ghosts becomes more aggressive and unpredictable as the game progresses. Initially, the ghosts may move relatively slowly and predictably, making them easier to evade. However, as players reach higher levels, the ghosts become faster and employ more sophisticated chasing and ambushing tactics, making them harder to outmaneuver.

*  **Power Pellet Placement:** The placement of Power Pellets, which temporarily allow Pac-Man to eat ghosts, becomes more strategic and challenging. In later levels, Power Pellets may be positioned in more remote or difficult-to-reach locations within the maze, requiring players to plan their routes carefully to maximize their effectiveness.

*  **Speed and Timing:** As players progress, the overall speed of the game increases, making it more difficult for Pac-Man to react quickly to changing situations. Additionally, the timing of ghost movements and other gameplay elements becomes more precise and unforgiving, requiring players to hone their reflexes and timing skills to succeed.

### Items/Power-ups

* **Pellets:** Small dots scattered throughout the maze that Pac-Man must eat to clear the level.

* **Power Pellets:** Larger dots located in the corners of the maze that allow Pac-Man to eat the ghosts for a short time.

* **Fruits:** Bonus items that appear periodically near the center of the maze, providing additional points when eaten.

### Enemies:

* **Ghosts:** The primary enemies in Pac-Man are the four ghosts, each with its own distinct behavior and movement pattern.

  - _Blinky (Red):_ The chaser, directly follows Pac-Man.

  - _Pinky (Pink):_ Attempts to position itself in front of Pac-Man.

  - _Inky (Blue):_ Uses a combination of Blinky's position and Pac-Man's position to determine its movement.

  - _Clyde (Orange):_ Alternates between chasing Pac-Man and moving towards a fixed corner of the maze.

* **Bosses:** 

Pac-Man does not feature traditional boss encounters. Instead, the primary challenge comes from navigating the maze and outsmarting the ghosts to clear each level.

* **Obstacles:**

  - _Walls:_ The maze is filled with walls that Pac-Man cannot pass through. These walls dictate the layout of the maze and create barriers that players must navigate around.

  - _Dead Ends:_ Some areas of the maze contain dead ends, forcing players to backtrack or find alternate routes to avoid getting trapped.

###  Collision layouts

In Pac-Man, the collision layouts of each level play a critical role in shaping the gameplay experience and determining the player's success. Here's an analysis of the collision layouts in each level:

* **Maze Structure:** Each level features a maze-like structure composed of walls and corridors. Walls serve as impassable barriers that Pac-Man cannot move through, while corridors allow him to traverse the maze freely. The arrangement of walls and corridors dictates the pathways available to Pac-Man and influences his movement strategy.

* **Dot Placement:** Small dots, also known as pellets, are scattered throughout the maze in specific patterns. These dots form paths for Pac-Man to follow and create opportunities for strategic movement and evasion. Eating all the dots is the primary objective of each level, and their placement affects the pacing and flow of gameplay.

* **Power Pellet Positioning:** Power Pellets, larger flashing dots that temporarily allow Pac-Man to eat ghosts, are strategically placed within the maze. Their locations often require players to navigate through areas with increased ghost density or riskier paths, adding to the challenge and excitement of gameplay.

* **Ghost Movement Patterns:** The collision layout of each level influences the movement patterns of the ghosts, which dynamically interact with Pac-Man as he navigates the maze. The arrangement of walls and corridors shapes the paths the ghosts can take and influences their behavior, such as chasing Pac-Man directly, ambushing him from strategic positions, or retreating to safe zones.

* **Dead Ends and Traps:** Some areas of the maze may contain dead ends or traps that can trap Pac-Man if he ventures too far into them. These dead ends force players to plan their routes carefully and avoid getting cornered by the ghosts.

## Gameplay: 

### Mechanics:

* **Movement:** Pac-Man moves through the maze using a 4-way joystick.

* **Eating Pellets:** Pac-Man eats pellets by moving over them, which adds points to the score.

* **Power Pellets:** Eating these temporarily turns ghosts blue, allowing Pac-Man to eat them for additional points.

* **Avoiding Ghosts:** Pac-Man must avoid the ghosts, or he loses a life. When Pac-Man eats a power pellet, ghosts become vulnerable for a limited time.

### **Objects:**

* **Player Character:**
   - Pac-Man: Controlled by the player, Pac-Man moves through the maze and interacts with other objects.

* **Non-Player Characters:**
   - Ghosts (Blinky, Pinky, Inky, Clyde): The main antagonists of the game, each ghost has its own behavior and movement pattern.
   
* **Room Objects (Walls):**
   - Walls: Walls (block movement), passages, and tunnels (allow quick travel from one side of the maze to the other)

* **Scoring/Health Objects:**
   - Pellets (10 points), Power Pellets (50 points), Fruits (100-5000 points depending on the level).
   
* **Controller Objects:**
   - Joystick: Controls Pac-Man's movement within the maze.
   - Button: Initiates gameplay and allows players to start the game.

### **Rules:**

* **Eating Dots:** Pac-Man must eat all the dots in the maze to clear the level and progress to the next one.

* **Avoiding Ghosts:** Pac-Man must avoid colliding with the ghosts, as doing so will result in losing a life.

* **Power Pellets:** When Pac-Man eats a Power Pellet, the ghosts turn blue, and Pac-Man can temporarily eat them for bonus points.

* **Scoring:** Points are awarded for eating dots, eating ghosts, and completing levels. The exact scoring system may vary depending on the version of Pac-Man being played.

* **Level Completion:** Clear all pellets to progress to the next level.

* **Lives:** Pac-Man starts with three lives and gains an extra life at 10,000 points.

* **Game Over:** The game ends when all lives are lost.

### **Events:**

* **Dot Eaten:** Triggered when Pac-Man eats a dot. This event updates the score and checks if all dots have been eaten to determine if the level is clear.

* **Ghost Eaten:** Triggered when Pac-Man eats a ghost after consuming a Power Pellet. This event updates the score and temporarily removes the ghost from the maze. Increases score (200, 400, 800, 1600 points).

* **Eating Pellets:** Increases score, removes pellet from maze.

* **Eating Power Pellets:** Turns ghosts blue, allows Pac-Man to eat them.

* **Collision with Ghost:** Triggered when Pac-Man collides with a ghost. This event deducts a life from Pac-Man and may trigger other actions, such as resetting Pac-Man's position.

### **Actions:**

* **Move Pac-Man:** Allows players to move Pac-Man using the joystick or directional keys.

* **Start Game:** Initiates gameplay when the start button is pressed.

* **Eat Dot:** Removes a dot from the maze and updates the score when Pac-Man moves over it.

* **Eat Ghost:** Removes a ghost from the maze and awards bonus points when Pac-Man eats it after consuming a Power Pellet.

## Controls: 

In the original arcade version of Pac-Man released in 1980, the user controls were simple and straightforward, primarily consisting of a joystick and a single button. Here's how these controls relate to user actions:

* **Joystick:**
   - The joystick allows players to control Pac-Man's movement within the maze. Players can push the joystick in four directions: up, down, left, and right.
   - Moving the joystick in a particular direction causes Pac-Man to move in that direction within the maze.

* **Button:**
   - The arcade cabinet typically featured a single button, often labeled as "Start" or "Player 1."
   - Pressing the button starts the game, allowing players to begin navigating Pac-Man through the maze.

![$_12](https://github.com/victorpeor/PAC-MAN-Proyecto1/assets/160216454/20b0de79-eb5c-47f8-be66-21d57dd50e8e)




