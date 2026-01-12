# Key User Stories
* As a player, I want to interact with objects in the environment so that I can pick up, move, collect, and destroy items in order to solve puzzles.
* As a player, I want to adjust the game settings so that I can customize audio, subtitles, and other options according to my preferences.
* As a player, I want to access my inventory so that I can view and use the items I have collected to find clues.
* As a player, I want to rewind or restart a level so that I can recover from mistakes or unsolvable puzzle states.

# Detailed Specifications
* Game Scope
  * The game will include 3–5 uniquely themed and visually distinct rooms designed to progressively increase in difficulty. Each room must contain a minimum of three puzzles with logical dependencies between them, requiring players to solve one puzzle to unlock access to the next. The final room will culminate in a climactic puzzle that leads to the victory and escape sequence.
* Physics
  * The game will implement Unreal Engine 5's Chaos Physics system to enable realistic rigid-body dynamics, collision, and friction. This will allow players to pick up, move, collect, and break objects within the environment, creating tactile and interactive puzzle-solving. Physics states will be synchronized in multiplayer using server-authoritative replication with client-side resimulation to maintain consistency.
* Multiplayer
  * A client-server architecture will be used, with the option to implement either a dedicated server or a listen server model. Unreal Engine's replication system will synchronize game state, including player positions, puzzle progress, and physics interactions, across all connected clients. The multiplayer mode will support up to four players in a cooperative experience.
* UI/HUD
  * The user interface will include a comprehensive heads-up display with a central countdown timer, a persistent inventory panel, and contextual hint buttons. A notepad feature will allow players to record clues in real time. The menu system will provide options to save/load progress, adjust settings, and quit the game, with clear visual prompts for interactions and auto-save confirmations.
* Accessibility
  * Key accessibility features will include fully remappable keyboard and mouse controls, adjustable subtitle font sizes, and color-blind-friendly visual design for puzzles. Additional options such as toggle-based interactions and audio visualization cues will be included to accommodate a wider range of player needs.
* Save System
  * The game will support three separate save slots, allowing multiple playthroughs. An auto-save system will trigger after each puzzle is completed and when the player advances to a new room. Manual save and load functionality will be accessible through the pause menu, preserving inventory, puzzle states, and timer progress.

# Metrics
* Responsiveness
  * Physics interactions must feel immediate. Client-side prediction masks latency, with server corrections resolved within 100ms to prevent visual disruption. UI elements must respond within 200ms to maintain a fluid user experience.
* Reliability
  * The game state must remain fully synchronized across all clients in multiplayer. The system must prevent irrecoverable desynchronization, and the save/load system must guarantee 100% data integrity.
* Projected Users
  * The game is designed for small-group cooperative play with up to 4 concurrent players per session. There are single player and multiplayer options. Initial users are the development team and course peers for testing, with scalability for future casual audiences.
* Performance
  * TBD
* Load Time
  * TBD

# Project Risks
* Physics Synchronization
  * Chaos Physics may behave non-deterministically across different hardware, causing multiplayer desynchronization. We mitigate this through a server-authoritative model with client resimulation and a time-rewind system that can revert to a known synchronized state if discrepancies occur.
* Multiplayer Desync
  * Network latency or packet loss could lead to players seeing inconsistent puzzle states. Our architecture uses state snapshot forcing and the rewind system as a recovery mechanism to re-synchronize all clients to the server's authoritative game state.
* Accessibility Gaps
  * The current requirements lack defined non-functional accessibility standards. We will implement a baseline including remappable controls, subtitle options, and color-blind modes to ensure the game is usable by our target audience.