## System Requirements
### Minimum Requirements
* Operating system - Windows 10, macOs or ChromeOS
* Memory - 4 GB for more
* Browser - latest version of Chrome, Firefox or other popular browser
* Internet Connection - stable connection with at least 10 Mbps download speed
* Screen Resolution - 1280 x 720 or higher
* Controller - keyboard and mouse

### Gameplay
**How to Play**
* Open the Unreal Engine project, then open the Content Drawer window
* Go to “All -> Content” and double-click the “MainMap” level to open it
* Select the green play button and start the game
* Move from room to room with WASD 
   * **NOTE:** Rooms will load one at a time, walk through a doorway to load the next room and unload the previous room. Once a room is unloaded, it won’t reload unless the game is restarted.
* Room 2 doors will unlock and swing open after 3 seconds of gameplay time

**Interact**
Interactable objects from a distance will display a white ring to notify the player that an interaction is nearby. This ring appears when the player is within range of the outer sphere (invisible to the player). When the player gets closer to the object, an “E” icon will appear and the player can now press “E” on the keyboard to interact with the object.

If pressing “E” fails the first time, make sure the line tracing line actually hits the object. If the line tracing line misses the object, the interaction will not go through.

For interactable objects that will perform an action, an alert will pop up on the left side of the screen to tell the player the object has been interacted with. 

Readable objects will appear the same as an interactable object (“E” icon above it), however once interacted with, the read window will display and pressing E again will close the window.

        <img width="1000" height="530" alt="Interact" src="https://github.com/user-attachments/assets/535534a3-e053-4c21-9461-d3202cebae5e" />


