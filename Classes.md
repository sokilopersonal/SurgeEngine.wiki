# CharacterBase
**CharacterBase** is the base class for characters, from which all characters must inherit.  

This class contains all the references to CharacterComponent's.  
```cs
public CharacterInput Input => input;
public CharacterSounds Sounds => sounds;
public CharacterCamera Camera => camera; 
public CharacterAnimation Animation => animation;
public CharacterEffects Effects => effects;
public CharacterModel Model => model;
public CharacterFlags Flags => flags;
public CharacterKinematics Kinematics => kinematics;
public CharacterLife Life => life;
```

When scripting, you can get the **CharacterBase** reference from any of these components.

# CharacterComponent
**CharacterComponent** is the base class for character components. All it does is store a character reference to have connection between all other components.  
```cs
public class CharacterComponent : MonoBehaviour
{
	public CharacterBase Character { get; private set; }

	public virtual void Set(CharacterBase character) => Character = character;
}
```

# IPointMarkerLoader
**IPointMarkerLoader** is an interface to load object state when character resets to the checkpoint.

```cs
public interface IPointMarkerLoader
{
	void Load();
}
```

# FState
The base implementation of the entity state.
Has several functions to override.
```cs
public abstract class FState
{
	public virtual void OnEnter() { }
	public virtual void OnExit() { }
	public virtual void OnTick(float dt) { }
	public virtual void OnFixedTick(float dt) { }
}
```

# FCharacterState
**FCharacterState** is the base class for character states. It has the character reference and references to its components. Inherited from FState.