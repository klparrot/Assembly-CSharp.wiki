# abstract class [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)

## Methods
###### public IEnumerable\<int[]\> Cells()

###### public bool Clamp(int min, int max)

###### public int GetExpansions()

###### public [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) GetExpansion(int i)

###### public int GetTypeID()

###### public int ScoreDelta([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol, [ScoreCounter](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.ScoreCounter) c)

###### public float GetMaxDim()

###### public void GetMesh([CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) data, out List\<[Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)\> volumeVerts, out List\<[Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)\> volumeNorms, out int[] volumeTriangles, out [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) volumeUVs)

