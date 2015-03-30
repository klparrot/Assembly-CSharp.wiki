# public struct [NotificationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent)
**Base Class**: ValueType  

## Fields
###### private [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) m_type

###### private [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### private float m_scale

###### private float m_timer

###### public const int TypeCount = 22

## Constructors
###### public NotificationEvent([Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public NotificationEvent([Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float delay)

###### public NotificationEvent([Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) notifications, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

## Methods
###### public bool UpdateEvent(float deltaTime)

###### public void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float alpha)

