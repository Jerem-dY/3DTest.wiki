In this page I'm gonna explain my gravity algorithm. There is 2 ways to do it.


## The first way (with *app.GetUpdateTime()*)

Here is the C++ code for it : 

``` cpp
inline bool gravity(float &dist, Ndk::Application &app, InitParams &initParams, Nz::Vector3f &vecGround, Nz::Vector3f &targetPos)
{
	if (dist > initParams.ground_radius)
	{
		vecGround *= app.GetUpdateTime();
		vecGround *= initParams.gravity;
		targetPos += vecGround;
		return false;
	}
	else
	{
		return true;
	}
}
```

1. We test if the distance between the camera and the center of the ground is strictly higher than the radius of the sphere, so, **if the camera is outside the sphere**

2. If it's *true* : 
    - We multiply the vector which indicate the direction of the ground per the update time of the application
    - We re-multiply it per the gravity
    - Then, we add it to the target position of our object
    - Finally, we return *false* to say that the object isn't on the ground

3. If it's *false* : 
    - We return *true* to says that the object is on the ground


***
Note that the gravity, to be efficient, would be about 0.3.

## The second way (with *Nz::GetElapsedMilliseconds()*)

``` cpp
inline bool gravity(float &dist, Ndk::Application &app, InitParams &initParams, Nz::Vector3f &vecGround, Nz::Vector3f &targetPos)
{
	if (dist > initParams.ground_radius)
	{
		vecGround /= Nz::ElapsedMilliseconds();
		vecGround *= initParams.gravity;
		targetPos += vecGround;
		return false;
	}
	else
	{
		return true;
	}
}
```
It's the same technic but it's more understandable because we use the famous formula _`v = d/t`_.

***
Note that the best gravity is about 10,000 ! 