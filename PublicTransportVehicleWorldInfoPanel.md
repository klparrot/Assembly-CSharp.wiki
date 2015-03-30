# [PublicTransportVehicleWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PublicTransportVehicleWorldInfoPanel)
**Base Class**: [VehicleWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleWorldInfoPanel)  

## Fields
###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Owner

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_VehicleType

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Line

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Passengers

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_DistanceTraveled

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_DistanceProgress

###### private float m_cachedCurrentProgress

###### private float m_cachedTotalProgress

###### private ushort m_cachedProgressVehicle

## Methods
###### protected void Start()

###### private void IconChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### protected void UpdateBindings()

###### private static string GetVehicleTypeIcon([VehicleInfo.VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) type)

###### public void OnModifyLineClicked()

