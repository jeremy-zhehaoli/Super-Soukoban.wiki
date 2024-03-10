# Content Index
1. Narrative structure
2. Analysis of each level
3. Gameplay
4. Controls
## Narrative structure
The background storyline of Super Soukoban typically revolves around the protagonist, often a warehouse worker or a character with a similar occupation, who finds themselves trapped in a series of warehouses or storage facilities filled with crates. As they progress through each level, they encounter increasingly complex puzzles and obstacles, such as locked doors, conveyor belts, and limited space, which require strategic thinking and problem-solving skills to overcome.
![warehousem](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/bba96a22-f8cd-4c79-9239-7a76527afcb7)
## Analysis of each level
### Level1
![lvl1](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/5f12592f-0c72-49a0-86b0-f6984721dcce)

3 boxes

3 checkpoints

90 steps limit

difficulty: easy

### Level2
![lvl2](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/986eaf43-adb0-4662-b028-bca44b0d78ca)

3 boxes

3 checkpoints

120 steps limit

difficulty: easy

### Level3
![lvl3](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/5df6e70f-f801-4b66-a1ba-7091674d7031)

5 boxes

5 checkpoints

50 steps limit

difficulty: easy

### Level4
![lvl4](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/ed2d1488-166c-478f-b1a1-28b5ed6c0d50)

4 boxes

4 checkpoints

140 steps limit

difficulty: easy

### Level5
![lvl5](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/b95cae32-fbe4-4c83-a196-793d57206396)

3 boxes

3 checkpoints

65 steps limit

difficulty: easy

### Level6
![lvl6](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/020ed062-17f4-44b7-adb7-74eb76cf020a)

5 boxes

5 checkpoints

60 steps limit

difficulty: easy

### Level7
![lvl7](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/2fc1ac10-4086-48df-99a4-12d1abdc372d)

5 boxes

5 checkpoints

80 steps limit

difficulty: easy

### Level8
![lvl8](https://github.com/jeremy-zhehaoli/Super-Soukoban/assets/137325879/48970e61-7b8e-4236-8fec-8fe846d22fa5)

6 boxes

6 checkpoints

160 steps limit

difficulty: easy to moderate

## Gameplay
1. **Player Character:**
   - The player controls a character who can move in four directions: up, down, left, and right.
   - The character interacts with crates by pushing them, but cannot pull them.
   - Movement actions are fired when the player presses directional keys.

2. **Crates:**
   - Crates are movable objects that the player can push around the game grid.
   - The player must strategically push crates onto target tiles to complete each level.
   - Crates cannot be pulled, and they cannot be pushed into walls or obstacles.
   - Events are raised when a crate is pushed, indicating its movement direction and destination.

3. **Walls and Obstacles:**
   - Walls and obstacles block the player's movement and the path of crates.
   - The player cannot move through walls or obstacles.
   - Events are raised when the player attempts to move into a wall or obstacle, preventing the movement action.

4. **Target Tiles:**
   - Target tiles are designated locations where crates must be placed to complete the level.
   - Once all crates are positioned on target tiles, the level is cleared, and the player progresses to the next level.
   - Events are raised when all the crates are placed on the target tile, triggering level completion.

5. **Controller Objects:**
   - Controller objects handle user input, translating player commands into movement actions for the character.
   - They also manage the game state, tracking the positions of crates, the player character, and target tiles.
   - Controller objects handle collision detection between the player, crates, walls, and target tiles, preventing illegal moves and resolving conflicts.

6. **Scoring/Health Objects:**
   - The player shouldn't walk more steps than the limit.
   - The fewer steps the player uses, the higher score the player gets.
## Controls
1. **Keyboard Controls:**
   - Arrow keys: The primary method for moving the player character in four directions (up, down, left, right).
   - Spacebar or Enter key: Used to confirm actions, such as pushing a crate or interacting with objects like doors or switches.
   - Other keys: Additional keys may be assigned for specific actions, such as restarting a level, accessing the menu, or using special abilities (if applicable).

2. **Gamepad Controls:**
   - Directional pad (D-pad) or left joystick: Similar to arrow keys on a keyboard, used for moving the player character in four directions.
   - Buttons (e.g., A, B, X, Y): Assigned to actions like pushing crates, confirming selections, or using special abilities.
   - Triggers and bumpers: Used for additional actions, such as rotating the camera or accessing menus.
   - Thumbsticks: Can be used for precise movement of the player character or navigating menus.