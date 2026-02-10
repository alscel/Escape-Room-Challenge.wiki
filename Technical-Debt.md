# Technical Debt List
## Shortcuts
* Configure all room resources to load when the game starts
* * This is faster than streaming loading and reduces loading times during gameplay. However, it can lead to longer initial loading times and higher memory usage, increasing the risk of lag and crashes.
* Contain all UI elements in a graph with too many nodes
* * This allows for faster connection of all UI elements in the initial stage. But it becomes difficult to maintain once issues occur, and these issues can affect each other, leading to larger vulnerabilities.
* Directly reference specific room Actors with UI elements
* * This allows for quick communication setup. However, the rooms are connected in series, and errors will occur if the Actor names are changed. It fails to achieve room independence.
* Copy and paste item blueprints
* * This involves performing repetitive logical operations on identical objects. It saves setting time, but if changes are needed, it requires making multiple time-consuming, repetitive modifications.
## Hacks
* Force to transfer the items that are stuck or can not be transferred due to angle issues
* * This can prevent players from being unable to obtain necessary items. But it can cause visual glitches such as teleporting through walls, which may reduce the overall experience of players.
* Allows users to manually scale UI elements
* * This allows users to better view UI elements and quickly fix issues with incorrect scaling. However, inconsistent scaling at certain resolutions can lead to problems that negatively impact the user experience, such as clipping issues.
* Trigger garbage collection at a specific point in time.
* * This can free up memory and resolve memory leak issues. But depending on the actions the player is performing during the collection process, it can also lead to performance lag or even crashes.
## Unfinished Work
* Not achieve the consistency between different rooms
* * Each room is built independently, and there are no transitions between the rooms. This may result in an inconsistent player experience and it potentially disrupts the continuity of the overall storyline.
* Not implement some of the items planned for the rooms
* * Only essential items are imported at first to ensure players can solve the puzzles, while the other objects are still in the list instead of the rooms. This allows players to complete the game smoothly, but it results in a lack of distractions and lowers the overall difficulty.
* Only Use CPU particles without implementing LOD or culling
* * This helps to achieve basic functionality quickly. However, it can lead to performance degradation when multiple effects are running simultaneously.
# Priorities
## High (Fix Now)
* Contain all UI elements in a graph with too many nodes
* Force to transfer the items that are stuck or can not be transferred due to angle issues
* Not achieve the consistency between different rooms
## Medium (Fix Within 2-3 Weeks)
* Configure all room resources to load when the game starts
* Directly reference specific room Actors with UI elements
* Copy and paste item blueprints
* Only Use CPU particles without implementing LOD or culling
## Low (Fix Later Whenever Have Time)
* Allows users to manually scale UI elements
* Trigger garbage collection at a specific point in time.
* Not implement some of the items planned for the rooms