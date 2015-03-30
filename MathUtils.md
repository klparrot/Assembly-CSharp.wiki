# public static class [MathUtils](https://github.com/cities-skylines/Assembly-CSharp/wiki/MathUtils)

## Methods
###### public static [Rect](http://docs.unity3d.com/ScriptReference/Rect.html) LerpRect([Rect](http://docs.unity3d.com/ScriptReference/Rect.html) src, [Rect](http://docs.unity3d.com/ScriptReference/Rect.html) dst, float lerp)

###### public static [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) SphericalToCartesian([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) v)

###### public static float Remap(float value, float srcMin, float srcMax, float dstMin, float dstMax)

###### public static float RemapClamp(float value, float srcMin, float srcMax, float dstMin, float dstMax)

###### public static [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) RemoveScale([Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) mat)

###### public static float Integrate(float src, float dst, float speed, float time)

###### public static float Determinant3x3([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c)

###### public static bool PointTetrahedronIntersect([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) p, out float u, out float v, out float t)

###### public static bool Solve([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r, out float u, out float v, out float t)

###### public static bool InsideFrustum([Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) a, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) b, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) c, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) d, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) e, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) f)

###### public static bool InsideFrustum([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, float radius, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) a, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) b, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) c, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) d, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) e, [Plane](http://docs.unity3d.com/ScriptReference/Plane.html) f)

###### public static float SmoothClamp01(float s)

###### public static float SmoothStep(float edge0, float edge1, float x)

###### public static float SmootherStep(float edge0, float edge1, float x)

