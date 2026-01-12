# What is the project?
Escape Room Challenge is a 3D first-person multiplayer escape room game developed using Unreal Engine 5.  Set in a horror-themed narrative environment, the game utilizes UE5's Chaos physics engine, emphasizing physics-based tactile interaction. Players must cooperate to solve progressively challenging puzzles across three different rooms, each containing at least three interconnected puzzles. The game employs a server-authoritative network model, combined with client-side prediction and resimulation techniques, to ensure a smooth and synchronized multiplayer experience.

# What problem does the project solve?
Traditional multiplayer 3D escape room games often suffer from several problems.
* Due to network latency, the physics engine can become unsynchronized, leading to inconsistencies in the state of objects seen by different players, or preventing one player's actions from being reflected in real-time on another player's screen.
* High hardware requirements or a lack of inclusive design limit the game's accessibility, resulting in suboptimal visual effects and user experience.
* Physical glitches or player errors can cause puzzles to become stuck, requiring a complete game restart.
* There are limitations in subsequent maintenance and further development of the game, preventing rapid updates.
This project addresses these issues in the following ways.
* It employs a server-authoritative model based on the Chaos physics engine to ensure that all players see a consistent world state while maintaining a smooth control experience.
* It uses Pixel Streaming technology to transmit the high-fidelity visual effects of UE5 to low-end devices via a web browser.
* It introduces a time-rewind mode, serving both as an in-game gameplay feature and a security measure for synchronization.
* It designs a modular interaction framework based on BPI to support an extensible and easily maintainable puzzle system.

# Who benefits from this project?
Players who enjoy 3D room escape games are the main beneficiaries. They can experience a higher-quality game without needing expensive equipment. Educators and other game developers can also benefit from it, as the game utilizes UE5 networking, physics synchronization, and BPI features that provide valuable design case studies, and its puzzles and collaborative elements are suitable for scenario-based education and teamwork exercises. Finally, our student team will gain valuable experience in designing and developing a complete project by creating this game, and may even have the opportunity to participate in its maintenance and updates in the future.

# What does the successful final project look like?
The successful project will implement the following versions and features.
* Core Gameplay
* * Has three fully functional horror-themed escape room scenarios, each containing at least three physics-based puzzles.
* * Uses Chaos Physics for seamless player interaction with movable objects, including grabbing and dropping.
* * Includes an inventory system with 3 item slots, accessible via a toggle button, allowing players to place and retrieve items.
* * Includes a time-reversal mechanism, allowing for the reversal of room or object states.
* * Uses a timer and a clean UI to provide players with an immersive experience.
* Multiplayer Gaming and Network Synchronization
* * Supports cooperative gameplay for multiple players.
* * Provides a consistent experience for all players, regardless of the quality of their console or monitor.
* * Uses resimulation technology to achieve smooth physics synchronization and prevent excessive lag.
* * Employs an object interaction handshake mechanism to prevent interference between the actions of different players, such as grabbing the same item.
* Player Customization
* * Offers a colorblind mode for puzzle elements and adjustable subtitle font sizes for visually impaired players.
* * Provides toggleable options such as grab controls for players with motor impairments.
* * Includes audio cues such as visual sound indicators for auditory prompts.
* Test Results
* * Conducts multiplayer synchronization tests under simulated network latency.
* * Ensures that object states are correctly restored through time-reversal integrity tests, without disrupting puzzle logic.
* * Ensures there are no critical errors or deadlocks in the game flow.