# Objects
The parameters of SU objects should be similar to the parameters in the game if you have worked with modding.

# Splines
The framework uses _Unity Splines_. To create a spline follow this: https://docs.unity3d.com/Packages/com.unity.splines@2.8/manual/create-a-spline.html  
Splines can be used by **ChangeMode*** and **ObjCameraPath(Target)** objects.  

## Spline types
There are 2 spline types:
- Single
- Double

### Single
Uses only 1 spline to calculate vectors.

### Double
Uses 2 splines to calculate vectors by getting the centered information between them.  

When using a double spline you can choose **Dominant Spline** (Left or Right) in ChangeMode* objects inspector. This option will depend on the order in which you created the left/right spline.  
If your vectors are screwed (Enable Gizmo), change the dominant spline mode.
Keep in mind that double spline is **experimental** and can be very buggy and unstable.

# Scripting new gameplay objects
To create an object that reacts to the player - create a class and inherit it from **StageObject**.

## Adding reaction
To add a reaction to the player, override the OnEnter function. This function provides the collider and the character instance ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#characterbase-class)).

### Example  
<img width="745" height="326" alt="rider64_HpNSPTc3V8" src="https://github.com/user-attachments/assets/1e549c97-eee2-4887-aaf0-b94ebb3ca934" />

# Adding reaction to checkpoint load
To do this you need the **IPointMarkerLoader** interface ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#ipointmarkerloader)).

## Example  
When loading the checkpoint, we need to return the bomb to its original state. Enable it and destroy any explosion particles, if there are any.
<img width="1004" height="867" alt="rider64_UFXW182Keo" src="https://github.com/user-attachments/assets/6d30144d-cb81-42de-86b7-401590b7ea2e" />

# Adding states to the character
You need to create a class and inherit it from **FCharacterState** ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#fcharacterstate)).  

Since **FCharacterState** is inherited from **FState**, you can override these functions:  
<img width="608" height="317" alt="rider64_kks7BjJuGp" src="https://github.com/user-attachments/assets/b308d350-f69f-48e5-be24-dcf9687b7775" />

## Actually adding states
**CharacterBase** has the **AddStates** function that you can override. Get StateMachine and then call the **AddState** function, pass the created instance of the state.  

_(For example, these are states created for Sonic)_  
<img width="768" height="528" alt="rider64_X2Rgfkm0qB" src="https://github.com/user-attachments/assets/0c8fd85c-3b4e-47b8-9d02-0e66cb18e4b6" />