
# THE DEPTH: INSIDE
### Lab 3 – Game Using WebGL (Individual)

## 1. Project Overview

The Depth: Inside is a 3D underwater submarine survival
horror game developed using HTML, CSS, JavaScript,
WebGL, and the Three.js library.

The player takes the role of a submarine crew member
who must maintain the submarine, survive underwater
threats, repair damaged systems, and explore the
dangerous ocean environment.

The game combines exploration, survival, resource
management, combat, and storytelling.

## 2. Project Objectives

- Develop an interactive 3D game using WebGL.
- Apply JavaScript programming in game development.
- Implement 3D environments and objects.
- Create player movement and camera controls.
- Implement interactive game mechanics.
- Understand real-time 3D rendering.
- Apply game design and programming concepts.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Interface and styling |
| JavaScript | Game logic and interactions |
| WebGL | 3D graphics rendering |
| Three.js r128 | 3D graphics library |
| GitHub | Source code repository |
| GitHub Codespaces | Development environment |

## 4. Game Description

The player is aboard an old submarine surrounded
by a dangerous underwater environment.

The main objective is to keep the submarine alive
while managing its systems and responding to
different underwater threats.

Players must monitor the submarine's condition,
repair damaged components, interact with crew
members, and defend the submarine against hostile
creatures.

## 5. Game Features

### 5.1 3D Environment
- Submarine interior.
- Underwater exterior environment.
- Ocean atmosphere and lighting.
- Submarine equipment and control stations.

### 5.2 Survival Mechanics
- Hull condition.
- Water management.
- Air management.
- Power management.
- Equipment repairs.

### 5.3 Game Modes
- Normal Mode.
- Medium Mode.
- Hard Mode.
- Endless Mode.

### 5.4 Player Interaction
- First-person movement.
- Mouse camera control.
- Interactive submarine stations.
- Crew conversations.
- Repair interactions.
- Exploration outside the submarine.

### 5.5 Combat
- Harpoon weapon.
- Hostile underwater creatures.
- Submarine horn.
- Defensive gameplay.

### 5.6 Additional Features
- Flashlight.
- Map.
- In-game reference book.
- Theme music and sound effects.
- Story sequences and endings.

## 6. Controls

| Key | Function |
|---|---|
| W | Move forward |
| A | Move left |
| S | Move backward |
| D | Move right |
| Shift | Sprint |
| Mouse | Look around |
| Left Click | Shoot |
| F | Toggle flashlight |
| M | Open map |
| E | Interact and repair |
| 1–9 | Select dialogue replies |
| B | Open book |
| X | Close book |
| N | Mute audio |
| P | Pause game |
| Space | Rise outside |
| C | Sink outside |
| Esc | Release mouse control |

## 7. Technical Implementation

The game uses Three.js, a JavaScript 3D graphics
library that uses WebGL for hardware-accelerated
rendering.

The THREE.WebGLRenderer is responsible for
rendering the 3D scene.

The game includes:

- 3D scene and camera setup.
- 3D models created using geometric objects.
- Materials, lighting, and environmental fog.
- Keyboard and mouse event handling.
- Animation and rendering loop.
- Interactive game objects.
- Game state and survival mechanics.

The game continuously updates its environment
and renders frames to display the gameplay.

## 8. Project Structure

The-Depth-Inside-WebGL/
|
|-- index.html
|-- README.md
|-- screenshots/
|
|-- .gitignore

The index.html file contains the main game,
including its HTML structure, CSS styling,
JavaScript logic, and Three.js implementation.

## 9. Installation and Execution

### Requirements
- Internet connection.
- Modern web browser.
- GitHub account.
- GitHub Codespaces.

### Steps

1. Open the GitHub repository.
2. Launch GitHub Codespaces.
3. Open the terminal.
4. Execute:

   python3 -m http.server 8000

5. Open the Ports tab.
6. Open port 8000 in the browser.
7. Wait for the game to load.
8. Select a game mode to begin.

## 10. Testing and Verification

The game should be tested for the following:

- Game loading and initialization.
- WebGL rendering.
- Player movement.
- Camera controls.
- Game mode selection.
- Submarine interactions.
- Repair mechanics.
- Combat mechanics.
- Pause and other interface controls.

Screenshots of actual gameplay and testing
are included in the screenshots folder.

## 11. Screenshots

Insert screenshots showing:

1. Main menu.
2. Submarine interior.
3. Underwater environment.
4. Gameplay and player movement.
5. Game interactions.
6. Codespaces terminal running the game.
7. GitHub repository.

## 12. Conclusion

The Depth: Inside demonstrates the development
of a 3D browser-based survival horror game
using WebGL and Three.js.

The project applies web development and
JavaScript programming concepts to create
an interactive underwater environment with
exploration, survival, combat, and storytelling.

The laboratory helped demonstrate the use
of WebGL-based rendering and the development
of an interactive 3D game.
