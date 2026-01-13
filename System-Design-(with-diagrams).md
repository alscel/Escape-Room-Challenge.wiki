# Main Architectural Components
* Simulation Core
  * Handles the physics Chaos Engine and network replication using a Resimulation model.
* Interaction Framework
  * Manages player-world interaction via a decoupled Blueprint Interface which is BPI_Interactable.
* State Management System
  * Controls game flow, puzzle dependencies via a PuzzleManager, and save/load serialization.
* Presentation Layer
  * Manages UI/UX, rendering, and the Pixel Streaming encoding pipeline for web deployment.
<img width="511" height="416" alt="Screenshot 2026-01-12 at 4 47 44 PM" src="https://github.com/user-attachments/assets/db693b93-e933-4bab-959b-449a328c2920" />

# How Components Communicate & Data Flow
* Server-Client Communication
  * Clients send input commands to the server. The server authoritatively processes physics and game logic, then replicates state back to clients via Unreal Replication system.
* Physics Synchronization
  * The Networked Physics Subsystem uses a RewindHistory buffer. Clients predict physics locally and resimulate if their prediction deviates from the server's authoritative result.
* Object Interaction
  * The Player Controller performs raycasts. Hit objects implementing the BPI_Interactable interface receive messages to trigger responses, enabling decoupled communication.
* Puzzle Logic
  * Puzzle objects call UPuzzleManager::SetPuzzleState. Dependent objects, like the doors, bind to event dispatchers and unlock when required puzzles are solved.
<img width="482" height="560" alt="Screenshot 2026-01-12 at 4 50 23 PM" src="https://github.com/user-attachments/assets/00fc8470-e1c7-43fd-9222-524b2121cee8" />

# Key Assumptions
* Unreal Engine 5 Chaos Physics and networking systems are sufficient for project needs without heavy customization.
* A stable network connection is assumed for multiplayer, with latency within tolerable bounds for the Resimulation model.
* The primary deployment target is Windows. The pixel streaming is assumed to be a viable solution for web deployment.
<img width="507" height="405" alt="Screenshot 2026-01-12 at 4 51 22 PM" src="https://github.com/user-attachments/assets/de894158-0a91-445b-b6f7-10f4df90ebbc" />