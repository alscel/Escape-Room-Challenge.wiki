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

### Player Controls
* **S -** Move backward
* **W -** Move forward
* **D -** Move right
* **A -** Move left
* **Mouse -** Look around
* **E -** Interact
* **Spacebar -** Jump
* **Esc -** Exit

### Troubleshooting
**Interacting In-game**

* If the “E” key is not working in game, ensure that you are close enough to the interactive object. A readable “E” icon should appear when in proximity. If this persists, restart the game and ensure that all game contents are downloaded.

**Unreal Engine Loading Time**
* Due to the contents of the game being quite large the first launch may cause the game to load slowly. This is normal, wait a few minutes for the project to fully load, if Unreal Engine does not load after an extended amount of time restart the project or ensure that the game engine is properly installed.

**Main Menu**
* If the main menu does not load when the game starts, click “LV_Main_Menu” under the UI folder in the content drawer. This will start up the main menu and connect to the MainMap for the game.

* **Tip:** To reduce any potential errors when starting the game, refer to the “System Requirements” section and ensure that your machine meets the minimum requirements to operate Unreal Engine. This will ensure that all game contents run and render correctly.
