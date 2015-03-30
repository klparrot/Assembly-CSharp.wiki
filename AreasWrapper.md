# public class [AreasWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/AreasWrapper)
**Implements**: [IAreas](https://github.com/cities-skylines/ICities/wiki/ICities.IAreas)  

## Fields
###### private [GameAreaManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaManager) m_gameAreaManager

###### private List\<[IAreasExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IAreasExtension)\> m_AreasExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public int startTileX { get; }

###### public int startTileZ { get; }

###### public int unlockedAreaCount { get; }

###### public int maxAreaCount { get; set; }

## Constructors
###### public AreasWrapper([GameAreaManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaManager) gameAreaManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnAreasExtensionsCreated()

###### private void OnAreasExtensionsReleased()

###### public void OnCanUnlockArea(int x, int z, ref bool result)

###### public void OnGetAreaPrice(uint ore, uint oil, uint forest, uint fertility, uint water, bool road, bool train, bool ship, bool plane, float landFlatness, ref int price)

###### public void OnUnlockArea(int x, int z)

###### public bool IsAreaUnlocked(int x, int z)

###### public bool CanUnlockArea(int x, int z)

###### public int GetAreaPrice(int x, int z)

###### public void UnlockArea(int x, int z, bool requireMoney)

###### private IEnumerator UnlockAreaAction(int x, int z, bool requireMoney)

###### private void UnlockAreaImpl(int x, int z, bool requireMoney)

