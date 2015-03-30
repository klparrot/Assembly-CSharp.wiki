# public class [TerrainPatch](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainPatch)

## Fields
###### public Texture2D m_heightMap

###### public Texture2D m_surfaceMapA

###### public Texture2D m_surfaceMapB

###### public Texture2D m_zoneLayout

###### public Texture2D[] m_waterHeight

###### public Texture2D[] m_waterSurfaceA

###### public Texture2D[] m_waterSurfaceB

###### public Vector4 m_heightMappingRaw

###### public Vector4 m_surfaceMappingRaw

###### public Vector4 m_heightMappingDetail

###### public Vector4 m_surfaceMappingDetail

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_surfaceModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_zonesModified

###### public Vector3 m_terrainPosition

###### public Vector3 m_waterPosition

###### public Bounds m_bounds

###### public object m_modifiedLock

###### public int m_x

###### public int m_z

###### public int m_simDetailIndex

###### public int m_tmpDetailIndex

###### public int m_rndDetailIndex

###### public int m_waterExists

###### public float m_flatness

###### public bool m_waterInitialized

## Constructors
###### public TerrainPatch(int x, int z)

## Methods
###### public void DestroyPatch()

###### public void ResizeControlTextures(bool hasDetails)

###### public void Refresh(bool updateWater, uint waterFrame)

###### public void Render([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderZones([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void RenderSubPatch(int level, [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Vector3 position, float patchSize, int minX, int maxX, int minZ, int maxZ)

###### private void RenderSubPatchZones(int level, [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Vector3 position, float patchSize, int minX, int maxX, int minZ, int maxZ)

###### public void SetTerrainMaterialProperties(MaterialPropertyBlock materialBlock)

###### public void SetTerrainMaterialProperties(Material material)

###### public void SetWaterMaterialProperties(MaterialPropertyBlock materialBlock)

###### public void SetWaterMaterialProperties(Material material)

