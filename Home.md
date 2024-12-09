# Space Shooter Game Documentation

## 1. Game Title
**Space Shooter Game**

---

## 2. Game Description
Space Shooter Game is a 2D game built with Python and Pygame. The player controls a spaceship which is at the bottom of the game window. The objective is to shoot and destroy incoming enemies descending from the top of the screen. The game ends when an enemy reaches the level of the player. The player earns points for each enemy destroyed, and the score is tracked throughout the gameplay. 

---

## 3. Features/Requirements
### Core Features:
- **Playable Character**:
  - A player-controlled spaceship that moves left and right using the arrow keys.
  - Shoots bullets to defeat enemies using the space bar.
- **Enemies**:
  - Multiple enemies descend from the top of the screen at various speeds.
  - The game ends when any enemy reaches the player's position.
- **Score System**:
  - The player's score is displayed and increases when enemies are defeated.
  - High score is saved and displayed in the game.
- **Background Music & Sound Effects**:
  - Background music plays continuously during the game.
  - Sound effects for shooting, collisions, and game over.

### Additional Considerations:
- **Collision Detection**:
  - Detects collisions between bullets and enemies.
- **Game Over Screen**:
  - Displays "GAME OVER" when an enemy reaches the player and offers a chance to restart.

---

## 4. Code Overview
### Main Components:
- **Initialization and Setup**:
  - Pygame is initialized, and the game window is set up.
  - Background, player, enemy, bullet images are loaded from specified directories.
- **Player Controls**:
  - The player moves left and right using the left arrow and right arrow keys.
  - The space bar key is used to shoot bullets.
- **Bullet Mechanics**:
  - Bullet moves upward from the player's position and resets when it reaches the top.
- **Enemy Mechanics**:
  - Enemies are created and positioned randomly on the screen.
  - Their positions are updated every frame, and they move downward at changing speeds based on the score.
- **Collision Detection**:
  - Utilizes a function that calculates the distance between the bullet and enemy to detect collisions.
- **Game Over Condition**:
  - If an enemy reaches the player's level, a "GAME OVER" message is displayed, and the game stops.

## 5. Initial Design

###Level Design
- The game starts with a basic wave of enemies.
- Enemies spawn at the top and move down the screen at a steady pace.
- The player's ship is positioned at the bottom center of the screen.

### Class Diagram (UML)
`+-----------------+           +----------------+
|    Player       |           |     Enemy      |
+-----------------+           +----------------+
| - position (x, y) |        | - position (x, y) |
| - score          |        | - speed         |
| - bullet_state   |        | - type          |
+-----------------+           +----------------+
| + move(direction) |        | + move_down()   |
| + shoot()         |        | + check_collision() |
| + update_score()  |        +----------------+
+-----------------+`

### Game Flow
- The player starts the game and moves left and right using the arrow keys.
- Enemies descend from the top of the screen, and the player must shoot them with bullets.
- Each enemy defeated increases the player's score.
- If an enemy reaches the bottom of the game window (player's position), the game ends.

## 6. Testing Plan

### Manual Testing Grid
| Feature               | Input                    | Expected Outcome                        | Actual Outcome        | Status   |
|-----------------------|--------------------------|------------------------------------------|-----------------------|----------|
| Player Movement       | Left/Right keys          | Player moves left or right               | Matches               | Pass     |
| Bullet Shooting       | Space bar key            | Bullet is fired and moves upward         | Matches               | Pass     |
| Enemy Movement        | Auto (in code)           | Enemies move downward at set intervals   | Matches               | Pass     |
| Collision Detection   | Bullet hits enemy        | Enemy is destroyed and score increases   | Matches               | Pass     |
| Game Over Condition   | Enemy reaches bottom     | Game ends with a "GAME OVER" message     | Matches               | Pass     |

### Screenshots and Videos
- Include screenshots of the gameplay, enemy destruction, and the "GAME OVER" screen.

---

## 7. Future Enhancements
- **Power-ups**: Introduce power-ups that the player can collect for temporary boosts (e.g., faster shooting).
- **Enemy Variations**: Add different types of enemies with unique behaviors.
- **Difficulty Scaling**: Increase the difficulty as the player progresses by making enemies move faster.
- **Level Progression**: Implement multiple levels with unique backgrounds and more challenging waves.

---

## 8. Written Evaluation

### Progress Against Features/Requirements
- **Implemented Features**:
  - All core features outlined in the initial plan have been successfully implemented.
- **Challenges Encountered**:
  - Fine-tuning enemy movement speed and collision detection logic.
- **What Went Well**:
  - The collision detection works as expected, and the player controls are responsive.
- **Lessons Learned**:
  - Gained hands-on experience with Pygame's event handling and real-time collision detection.
- **Future Enhancements**:
  - Adding different enemy types with varying movement patterns.
  - Implementing additional game levels with increased difficulty.
  - Including a power-up system to add variety and strategy.

---

## 9. References and Resources
- [Pygame Documentation](https://www.pygame.org/docs/)
- Font and images used in the project are sourced from personal resources and open assets.

---

### **End of Documentation**
