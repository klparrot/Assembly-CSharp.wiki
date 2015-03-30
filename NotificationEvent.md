# [NotificationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent)
**Base Class**: System.ValueType  

## Fields
###### private [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) m_type

###### private [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### private float m_scale

###### private float m_timer

###### public const int TypeCount = 22

## Methods
###### public bool UpdateEvent(float deltaTime)

###### public void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float alpha)

