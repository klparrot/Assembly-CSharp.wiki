# [MathUtils](https://github.com/cities-skylines/Assembly-CSharp/wiki/MathUtils)

## Methods
###### public static [UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) LerpRect([UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) src, [UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) dst, float lerp)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) SphericalToCartesian([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) v)

###### public static float Remap(float value, float srcMin, float srcMax, float dstMin, float dstMax)

###### public static float RemapClamp(float value, float srcMin, float srcMax, float dstMin, float dstMax)

###### public static [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) RemoveScale([UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) mat)

###### public static float Integrate(float src, float dst, float speed, float time)

###### public static float Determinant3x3([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c)

###### public static bool PointTetrahedronIntersect([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) p, out float u, out float v, out float t)

###### public static bool Solve([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r, out float u, out float v, out float t)

###### public static bool InsideFrustum([UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) a, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) b, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) c, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) d, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) e, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) f)

###### public static bool InsideFrustum([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, float radius, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) a, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) b, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) c, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) d, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) e, [UnityEngine.Plane](http://docs.unity3d.com/ScriptReference/Plane.html) f)

###### public static float SmoothClamp01(float s)

###### public static float SmoothStep(float edge0, float edge1, float x)

###### public static float SmootherStep(float edge0, float edge1, float x)

