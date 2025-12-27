# Welcome to the SurgeEngine wiki!
Here you will find a guide on how to use the framework.

> [!IMPORTANT]
> In order to use this **framework**, you must have **proper knowledge** of C# and Unity Engine.   
> I won't help with any simple and stupid questions (e.g. "What does a virtual function mean?"). If the question is more complex, then it's fine.

# Audio engine
For the audio engine we use FMOD. The framework itself (regular using) can work without any installed FMOD software, but if you want to add/edit sounds, you have to install FMOD Studio. [See](https://www.fmod.com/download)

# Debug
The framework has the debug features that also work in the build.  
## To enable them: 
1. Open the save data folder (Windows: Users\YourUser\AppData\LocalLow\OneCore\Surge Engine).
2. Edit the **GameData.json** file and set the _isDebug_ to true.

## Debug hotkeys
- F1 - Toggle Game HUD
- F2 - Toggle Character Statistics
- Middle Mouse Button - Enable free camera

### Free camera input
- WASD - Move
- Q/E - Move up/down
- F - Teleport character near the camera
- Z - Toggle time