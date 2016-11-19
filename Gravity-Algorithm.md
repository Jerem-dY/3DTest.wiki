In this page I'm gonna explain my gravity algorithm.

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