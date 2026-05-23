# Objects
The parameters of SU objects should be similar to the parameters in the game if you have worked with modding.

# Character Modes
The framework has three character modes: 2D, Forward, and Dash (the latter two function identically).  
Each mode automatically searches for splines using a filter (for example, 2D searches only for splines tagged with “SideView”).

> [!IMPORTANT]
> This searching is experimental and can be buggy.

## Changing modes
To change the character mode, you should use **ChangeMode*** objects.  

<img width="1646" height="1133" alt="image" src="https://github.com/user-attachments/assets/1aee4d59-d799-4863-a42a-fb1877b07b3d" />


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

> [!IMPORTANT]
Keep in mind that double spline type is **experimental** and can be very buggy and unstable.

## Spline tags
Unleashed uses tags for splines to determine what a given spline is intended for. 
### The tags are:
- @QS - Quickstep  
- @SV - SideView  
- @DP - DashPath  
- @GR - Grind  

The framework however, only uses @QS, @SV and @GR tags.

## HESpline
This is the component which is used to determine the gameplay spline. It will be automatically added on splines import.

To make the **ChangeMode*** objects "react" to your splines, you should add this component and assign the spline tag.  

<img width="533" height="235" alt="Unity_wL91JFQz6T" src="https://github.com/user-attachments/assets/46aef79c-d522-4b83-809b-226b27d773ef"/>

> [!NOTE]
> When importing splines from HE1 XML using HE1 Tools, the framework will automatically assign the spline tag.  
> The HESpline ID is only required for the importer.

> [!NOTE]
> If the imported spline is a **Rail**, the importer will automatically add a Rail component and generate collision for it.

# Scripting new gameplay objects
To create an object that reacts to the player - create a class and inherit it from **StageObject**.

## Adding reaction
To add a reaction to the player, override the OnEnter function. This function provides the collider and the character instance ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#characterbase-class)).

### Example  
```cs
public class HyperBomb : StageObject
{
	public override void OnEnter(Collider msg, CharacterBase context)
	{ 
		base.OnEnter(msg, context);

		if (context.Life.IsDead == false)
		{
			// Detonate!!!
		}
	}
}
```

# Adding reaction to checkpoint load
To do this you need the **IPointMarkerLoader** interface ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#ipointmarkerloader)).

## Example  
When loading the checkpoint, we need to return the bomb to its original state. Enable it and destroy any explosion particles, if there are any.
```cs
public class Bomb : StageObject, IPointMarkerLoader
{
	private ParticleSystem _currentExplosion;
	
	public override void OnEnter(Collider msg, CharacterBase context)
	{
		base.OnEnter(msg, context);

		// Some code
	}

	public void Load()
	{
		gameObject.SetActive(true);
		
		if (_currentExplosion != null)
		{
			Destroy(_currentExplosion.gameObject);
		}
	}
}
```

# Adding states
You need to create a class and inherit it from **FState** ([See](https://github.com/sokilopersonal/SurgeEngine/wiki/Classes#fcharacterstate)).  
To add it you need a state machine. FStateMachine is a regular C# class, so it can be created by using _new_ keyword (See CharacterBase class for an example). Call the **AddState** function, pass the created instance of the state.

> [!IMPORTANT]
> When coding a state that controls the velocity of the owner body, make sure to do all velocity calculation **before** entering other states or make them execute in the correct order.  
> Otherwise, when entering another state you will have unnecessary speed left that you don't want.