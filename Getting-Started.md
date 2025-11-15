# System requirements
This project uses Unity 6000.2.10f1 and HDRP (High Definition Render Pipeline).  
Make sure your hardware supports it. [**Check**](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.4/manual/System-Requirements.html#unity-player-system-requirements)  

<img width="709" height="425" alt="image" src="https://github.com/user-attachments/assets/39e235d5-c378-4c4b-aee7-81db54cf4c7e" />

# Setting up a scene
We use Zenject in our project, so we need a context to install the player entity.
To do this: 
1. Drag and drop the _GameplaySceneContext_ prefab in the scene hierarchy. You can find it in the "Source/Prefabs/DI" folder.
2. Find the "SpawnPoint" object under the context game object and place it anywhere you like.
3. Choose "StartType", speed and time. Start type changes the player's start animation and camera animation, speed is... speed and time is "out of control" time (you can also edit these in the GameplaySceneContext inspector).
4. PROFIT.

No layers are required for the player to stand on the surface (so just "Default").

There is also an other way to setup a scene: create an empty scene, open "Surge Engine" tab, click "Validate Scene", click "Yes".  
> [!TIP]
You can also use a _Scene Template_: File -> New Scene -> Modern Stage -> Create.

# Placing objects
I created **Asset Manager** that allows you to easily place framework objects. To open it press "Asset Manager" button on the toolbar.  
- **Read "How to use".**