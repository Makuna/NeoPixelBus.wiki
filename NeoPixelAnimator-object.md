[NeoPixelAnimator object API](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelAnimator-object-API)  

The NeoPixelAnimator manages the timing and lifetime for animations.  It does not provide specific animations effects, as these are varied and specific to the application and left for you to create.  

All time values are by default in milliseconds but can be changed to manage long duration animations as well.  
NOTE:  NeoPixelBus::Show() must still be called to push the color state to the physical NeoPixels.

## Getting Started
For each animation you start, you will need to provide a function that will "apply" the animation with the given progress.  The function will called with a AnimationParam structure which contains three properties about the animation to update, one will be the progress.

To "apply" an animation takes several small pieces of code:  

First, apply an optional curve to the AnimationParam.progress.  This progress is a linear time value from 0.0f at the start of the animation to 1.0f at the end of the animation.  The term "linear time" means that progress will map 1:1 to real time.  But sometimes what you want is to simulate "mass" so that the animation feels like it starts slow but ends up faster.  To do this, we just modify the given progress by using a curve equation that will "ease-in", "ease-out", or "ease in and out".  More on this subject below.  

Second, use the progress to effect the animation.  The animation maybe just moving one lit pixel along a strip of pixels, or it maybe blending from one color to another.  

Lastly, apply the changes to the NeoPixelBus.  Usually you will just call SetPixelColor somewhere in the animation function; but you won't call NeoPixelBus::Show() as that is always left in the Loop().  

To keep the NeoPixelAnimator running, you will need to call UpdateAnimations() in the Loop() of the sketch.  Usually you will follow it with a Show() like this.
```
    animations.UpdateAnimations();
    strip.Show();
```

## Easing equations
Most easing equations are grouped by three basic types.  
Ease In - Calculates a progress that is accelerating from a complete stop with no velocity.  
Ease Out - Calculates a progress that is decelerating toward a complete stop.  
Ease In/Out - Calculates a progress that is accelerating from a complete stop until the halfway point at which time it then decelerates toward a complete stop at the end.

In the NeoEase class you will find a whole series of these functions; each with a different curve.  A great place to see them visualized is at [Gizam.com Easing](http://www.gizma.com/easing).

This first set are basically similar curve shapes but with more pronounced acceleration as you progress down the list.  
QuadraticIn  
QuadraticOut  
QuadraticInOut  
CubicIn  
CubicOut  
CubicInOut  
QuarticIn  
QuarticOut  
QuarticInOut  
QuinticIn  
QuinticOut  
QuinticInOut  
SinusoidalIn  
SinusoidalOut  
SinusoidalInOut  
ExponentialIn  
ExponentialOut  
ExponentialInOut  

The following equations have a more circular shape to the curve.  They have a much more dramatic ease at the end.  
CircularIn  
CircularOut  
CircularInOut  
