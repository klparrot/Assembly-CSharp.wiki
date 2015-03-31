# public class [TransferManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[TransferManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager), [TransferProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_unitCount

###### private [TransferOffer[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) m_outgoingOffers

###### private [TransferOffer[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) m_incomingOffers

###### private ushort[] m_outgoingCount

###### private ushort[] m_incomingCount

###### private int[] m_outgoingAmount

###### private int[] m_incomingAmount

###### public const int TRANSFER_REASON_COUNT = 64

###### public const int TRANSFER_PRIORITY_COUNT = 8

###### public const int TRANSFER_OFFER_COUNT = 256

###### public const float REASON_CELL_SIZE_SMALL = 37,5

###### public const float REASON_CELL_SIZE_LARGE = 270

###### public const float LARGE_POS_LIMIT = 4800

## Methods
###### protected void Awake()

###### private static float GetDistanceMultiplier([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material)

###### private static [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) GetFrameReason(int frameIndex)

###### private void MatchOffers([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material)

###### private void StartTransfer([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offerOut, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offerIn)

###### public void AddOutgoingOffer([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void AddIncomingOffer([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void RemoveOutgoingOffer([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void RemoveIncomingOffer([TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void RemoveAllOffers([TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### protected void SimulationStepImpl(int subStep)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

