# How to Get the Code
### Phase 1
Install Prerequisites and Unreal Engine (Skip this step if you already have Unreal Engine installed)  
  * Go to the [Epic Games official website](https://www.epicgames.com/site/en-US/home) and sign up for a free account.   
  * Click the download button on the right upper corner to download the Epic Games launcher, and follow the instruction to install it.  
  * Open the Epic Games launcher and sign in with the account created just now.  
  * Click on the Unreal Engine tab on the left sidebar and then click the Install Engine button. The launcher will prompt you to choose an install location and select components. Choose the default settings.  
  * After making all choices, click the Install button.  
  * The files are large, it may sometimes take a long time to download and install them.

### Phase 2
Get the Game Files from GitHub  
  * Go to the [Git official website](https://git-scm.com/) to install it on your device (Skip this step if you already have it installed).  
  * Go to the [Escape Room Challenge repository](https://github.com/alscel/Escape-Room-Challenge) on GitHub. Click the green Code button and copy the URL provided. It should usually be HTTPS, but you can choose the other options if you prefer.  
  * Open a terminal and type the command “git clone URL\_cloned”, remember to replace URL\_cloned with the URL you get from the repository. Then press enter.  
  * The game folder is now downloaded to your computer. This may take a while as the files are large.

# How to Set It Up
* Install [Unreal Engine](https://www.unrealengine.com/en-US/download)
* Follow this [video](https://youtu.be/n3x1fErlmYA?si=yATomI6V5rrKfJNY) to link the repository to Unreal Engine

# How to Run It
* Navigate to the folder where the cloned game repository is. 
* Open "Escape-Room-Challenge/UE-Game/EscapeRoomChallenge/EscapeRoomChallenge.uproject"
* The Unreal Editor will now open, loading the entire project. This may take a few minutes, especially for the first-time player
* Once the loading is complete, you will be able to start the game in the editor window

# Where Things Live in the Repo
* The Unreal Engine game exists in the folder: UE-Game/EscapeRoomChallenge
* The UEGitPlugin implements file locking for the project
* Other documents are located at the top of the repository