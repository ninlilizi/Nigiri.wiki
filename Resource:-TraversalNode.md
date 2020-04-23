Stores the Sparse Octree traversal data.  
This is kept separate from the data payloads to reduce VRAM pressure during traversal.  


## Structure (4B / 32b)
uint32 packedBitfield  

> RO = Relative offset, 18b  
OD = Depth TTL, 4b  
BO = Bitfield occupancy, 8b  
IF = Is far pointer?, 1b  
IM = Is waiting for mipmap?, 1b  
>  
>[RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO] [RO]  
[RO] [RO] [OD] [OD] [OD] [OD] [BO] [BO] [BO] [BO] [BO] [BO] [BO] [BO] [IF] [IM]  


## API 
### Shader  
TraversalNode.**PackStruct**(relativeOffset, ttl, occupancyBitmap, isFarPTR, isWaitingForMipmap)  
* Packs entire bitfield  
uint32 **relativeOffset** - _Difference between this node and target reference offset_  
uint32 **ttl** - _4b, Time-To-Live value for remaining node depth_  
uint32 **occupancyBitmap** - _8b, bitmap of occupied voxels at referenced offset_  
uint32 **isFarPTR** - _bool, if offset is reference to fat offset buffer_  
uint32 **isWaitingForMipmap** - _bool, if node requires filtering_  
***  
TraversalNode.**UnPackStruct**(relativeOffset, uint ttl, occupancyBitmap, isFarPTR, out uint isWaitingForMipmap)  
* Unpacks entire bitfield  
out uint32 **relativeOffset** - _Difference between this node and target reference offset_  
out uint32 **ttl** - _4b, Time-To-Live value for remaining node depth_  
out uint32 **occupancyBitmap** - _8b, bitmap of occupied voxels at referenced offset_  
out uint32 **isFarPTR** - _bool, if offset is reference to fat offset buffer_  
out uint32 **isWaitingForMipmap** - _bool, if node requires filtering_ 
***  
TraversalNode.**Intialize**()  
* Initializes node  
_(This is only required if instantiating a node and not writing any values before leaving the function)_  
***  
TraversalNode.**GetRelativeOffset**()  
* Gets the relative offset  
***  
TraversalNode.**SetRelativeOffset**(uint value)  
* Sets the relative offset  
***  
TraversalNode.**GetIsFarPTR**()  
* Returns whether node is a far pointer  
***  
TraversalNode.**GetIsWaitingForMipmap**()  
* Returns whether node needs mipmapping  
***  
TraversalNode.**SetIsWaitingForMipmap**(uint value)  
* Sets whether node needs mipmapping  
***  
TraversalNode.**GetTTL**()  
* Returns TTL  
***  
TraversalNode.**GetOccupancyBit**(int index)  
* Returns single occupancy bit  
***  
TraversalNode.**GetOccupancyBit**(int index, uint occupancyBitmap)  
* Returns single occupancy bit  
*** 
TraversalNode.**SetOccupancyBitmap**(uint bitmap)  
* Sets occupancy bitmap  
***  
TraversalNode.**GetOccupancyBitmap**()  
* Gets occupancy bitmap  
***  

## Reference files  

### C#  
[Scripts/NKLI.Nigiri.SVO.TraversalNode.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.TraversalNode.cs)  

### Shaders 
[Resources/NKLI_Nigiri_SVOTraversalNode.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOTraversalNode.cginc)