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