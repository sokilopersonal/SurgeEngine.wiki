# Unleashed objects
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