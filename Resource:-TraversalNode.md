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
TraversalNode.**Intialize**()  
* Initializes node  
***  
TraversalNode.**GetRelativeOffset**()  
* Gets the relative offset  
***  
TraversalNode.**SetRelativeOffset**(uint value)  
* Sets the relative offset  
***  
TraversalNode.**GetIsFarPTR**()  
* Returns whethernode is a far pointer  
***  
TraversalNode.**GetIsWaitingForMipmap**()  
* Returns whethernode needs mipmapping  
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
TraversalNode.**SetOccupancyBitmap**(uint bitmap)  
* Sets occupancy bitmap  
***  


## Reference files  

### C#  
[Scripts/NKLI.Nigiri.SVO.TraversalNode.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.TraversalNode.cs)  


### Shaders 
[Resources/NKLI_Nigiri_SVOTraversalNode.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOTraversalNode.cginc)