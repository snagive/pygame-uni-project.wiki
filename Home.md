Welcome to the pygame-uni-project wiki!
This is just general information about our space invader project.
Game tittle : Space Inveder
• Describe the storyline of your game  
• Bullet point the features/requirements 
• Include initial design documentation such as level designs or UML Class Diagrams / Use Case 
• Testing of features – screenshots, unit tests, or manual ‘blackbox’ testing grids (predicted vs actual 
results)  
• Written evaluation of progress against features/requirements

Game title 
• Describe the storyline of your game 
• Bullet point the features/requirements 
• Include initial design documentation such as level designs or UML Class Diagrams / Use Case 
• Testing of features – screenshots, unit tests, or manual ‘black box’ testing grids (predicted vs actual results) 
• Written evaluation of progress against features/requirements

Storyline In the year 2250, humanity has expanded beyond Earth and established colonies across the galaxy. However, peace is shattered when a hostile alien race known as the Zarkonians launches a massive invasion, threatening to conquer human settlements and harvest natural resources. As a skilled pilot trained for defence, you are the last line of hope against the extraterrestrial onslaught.
Pygame space invaders
plane
1.install py 
game
2.setup the game loop
3.creat the spaceship
4.lasers of spaceship & aliens
5.creat obstacles
6.Creat Aliens
7.creat mystery ship
8.cheak for collisions
9.game over
10.Add scoring
11.add high score
12.add sound

Game brief
"Space Invaders" is an interactive 2D space adventure game that allows players to navigate through various galaxies, complete missions, and engage in battles against alien adversaries. Players will control a spaceship, gather resources, and upgrade their ship’s capabilities to survive the challenges of space exploration. The game features pixel art graphics, a dynamic soundtrack, and an engaging storyline that unfolds through player choices and missions.
This project aims to combine engaging gameplay mechanics with an immersive atmosphere, appealing to both casual gamers and enthusiasts of space exploration. By utilizing Python with Pygame, the project provides an excellent opportunity for collaborative development and learning within game programming
Building Pygame
1.	Clone the Repository:
bash
git clone https://github.com/pygame/pygame.git
cd pygame
2.	Install Pygame:
o	Within the cloned directory, you can build and install Pygame using:
bash
python3 setup.py build
python3 setup.py install

Step 1: Install Python
1.	Download Python:
o	Go to the [official Python website](https://www.python.org/downloads/) and download the latest version of Python (3.6 or higher).
2.	Install Python:
o	Run the installer and ensure to check the box that says "Add Python to PATH" before clicking "Install Now".
Step 2: Install Visual Studio Code
1.	Download VS Code:
o	Go to the [Visual Studio Code website](https://code.visualstudio.com/) and download the installer for your operating system.
2.	Install VS Code:
o	Run the installer and follow the instructions.
Step 3: Install Pygame
1.	Open Command Prompt/Terminal:
o	On Windows, search for cmd or PowerShell.
o	On macOS, open Terminal.
2.	Upgrade pip (Python package installer):
bash
python -m pip install --upgrade pip
3.	Install Pygame:
o	Run the following command to install Pygame via pip:
bash
pip install pygame
Step 4: Install Required Development Tools (Optional)
•	Windows: 
o	Make sure you have Visual Studio Build Tools installed, which can be downloaded from [here](https://visualstudio.microsoft.com/visual-cpp-build-tools/). During installation, select the C++ build tools workload.
Write Your First Pygame Code
1.	Create a Simple Pygame Script:
o	In main.py, add the following basic Pygame code:
import pygame
import sys
import math
from random import randint
from pygame import mixer

from pygame.constants import K_LEFT, KEYDOWN
pygame.init()

screen = pygame.display.set_mode((800,600))



font = pygame.font.Font("font/GameOfSquids.ttf" , 25)
fontX = 10
fontY = 10
git 
bullet_state = None

Background
The game unfolds across space stations, showcasing a diverse universe filled with asteroids, space debris, and vibrant celestial backgrounds.
 
The Zarkonians: A technologically advanced species, the Zarkonians were once peaceful but turned aggressive due to a lack of resources in their home system. They fly different types of ships, each with unique abilities and attack patterns.


Main Characters
•	Player: You play as pilot with a personal spaceship against the aliens after they destroyed your home base.



          
 	 

•	
Gameplay Mechanics
1.	Levels: The game consists of multiple levels, each representing a different location (e.g., Earth Orbit, Mars Colony, Asteroid Belt, and Zarkonian Homeworld).
2.	Enemy Types:
o	Scout Ships: Weak but numerous; they often attack in waves.
o	Brutes: Heavily armored ships that fire powerful projectiles.
o	Drones: Fast-moving enemies that can dodge attacks, requiring precise aim to defeat.
o	Boss Ships: Encountered at the end of each level; each has unique attack patterns and strategies.


       


3.	Power-Ups: Collect power-ups during battles for temporary boosts, including:
o	Shield: Provides temporary invulnerability.
o	Fire Rate Boost: Increases your firing speed.
o	Smart Missiles: Guided missiles that target the nearest enemy.
4.	Environment Interactions: Include obstacles, such as asteroids and space debris that can be used strategically to block enemy shots or hide from attacks.
5.	Upgrades: After each level, use points earned from defeating enemies to upgrade your ship's weapons, shields, and speed.
Endgame Scenario
After clearing through waves of enemies and powerful Zarkonian bosses, Commander Alex Nova discovers that the Zarkonians are being controlled by a mysterious artifact known as the Nova Core, hidden deep within their home planet. The final confrontation involves not just defeating the Zarkonian commander but also destroying the core to free the Zarkonians from their aggression and restore peace.
Conclusion
In the end, the player's successful defense not only saves human colonies but also finds a way to communicate with the surviving Zarkonians, paving the way for a potential alliance and exploration of the cosmos together.
Enhancements
This storyline can be expanded with cutscenes, character development, and side missions that reveal more about the Zarkonians and humanity's past, making the game engaging and rich in narrative.
Feel free to modify or expand on this storyline to better align with your vision for the game!
Regenerate Response
Add Anything
Drop pdf file here to add it to the conversation