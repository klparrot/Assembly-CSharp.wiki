# [TerrainPatch](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainPatch)

## Fields
###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_heightMap

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_surfaceMapA

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_surfaceMapB

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_zoneLayout

###### public [UnityEngine.Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_waterHeight

###### public [UnityEngine.Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_waterSurfaceA

###### public [UnityEngine.Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_waterSurfaceB

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_heightMappingRaw

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_surfaceMappingRaw

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_heightMappingDetail

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_surfaceMappingDetail

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_surfaceModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_zonesModified

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_terrainPosition

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_waterPosition

###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_bounds

###### public object m_modifiedLock

###### public int m_x

###### public int m_z

###### public int m_simDetailIndex

###### public int m_tmpDetailIndex

###### public int m_rndDetailIndex

###### public int m_waterExists

###### public float m_flatness

###### public bool m_waterInitialized

## Methods
###### public void DestroyPatch()

###### public void ResizeControlTextures(bool hasDetails)

###### public void Refresh(bool updateWater, uint waterFrame)

###### public void Render([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderZones([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void RenderSubPatch(int level, [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float patchSize, int minX, int maxX, int minZ, int maxZ)

###### private void RenderSubPatchZones(int level, [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float patchSize, int minX, int maxX, int minZ, int maxZ)

###### public void SetTerrainMaterialProperties([UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetTerrainMaterialProperties([UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material)

###### public void SetWaterMaterialProperties([UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetWaterMaterialProperties([UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material)

