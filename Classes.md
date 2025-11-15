# CharacterBase
**CharacterBase** is the base class for characters, from which all characters must inherit.  

This class contains all the references to CharacterComponent's.  
<img width="622" height="519" alt="rider64_Jvb5SbQjjG" src="https://github.com/user-attachments/assets/0377ddf8-d40a-44dd-8145-e786c6d560c8" />  

When scripting, you can get the **CharacterBase** reference from any of these components.

# CharacterComponent
**CharacterComponent** is the base class for character components. All it does is store a character reference to have connection between all other components.  
<img width="841" height="221" alt="rider64_6XVaj5WSYt" src="https://github.com/user-attachments/assets/4713326e-85eb-4796-b3f7-76fbfc672348" />

# IPointMarkerLoader
**IPointMarkerLoader** is an interface to load object state when character resets to the checkpoint.

# FCharacterState
**FCharacterState** is the base class for character states. It has the character reference and references to its components.