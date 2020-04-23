## Features  
* Multi-threaded.  
* Asynchronous GPU operations.  
* Progressive tree construction with priority-based triage.  
* Progressive mip filtering, organised into waves for efficiency.  
* Performant: Less than 4% GPU utilization on an RTX2080S.  
* Auto-CPU usage scaling. Won't get in the way of your game logic.  
* Easy to integrate, instantiable object.  

## Usage

### Instantiation  
> // Instantiate SVO Tree  
> **SVO** = ScriptableObject.CreateInstance<NKLI.Nigiri.SVO.Tree>();  
> **SVO**.Create(_attached_camera_, _max_depth_, _max_nodes_);  
>
> // Instantiate voxelizer  
> **voxelizer** = new NKLI.Nigiri.SVO.Voxelizer(**SVO**, _emmissive_intensity_, _shadow_strength_, _occlusion_gain_, _gi_area_world_size_);  


### Destruction  
> // Dispose voxelizer  
> **voxelizer**.Dispose();  
>
> // Destroy SVO  
> NKLI.Nigiri.Helpers.DestroyScriptableObject(ref **SVO**);  


### Voxelize scene  
> // Update voxelization parameters  
> **voxelizer**.UpdateParameters(_emmissive_intensity_, _shadow_strength_, _occlusion_gain_);
>
> // Voxelize scene  
> **voxelizer**.VoxelizeScene(_sample_count, [_position_texture_](https://github.com/ninlilizi/Nigiri/wiki/Resource:-Position-Texture), _lighting_texture_, _mask_buffer_);  
>
> // Split nodes  
> **voxelizer**.SplitNodes();  
>
> // Mipmap nodes  
> **voxelizer**.MipmapNodes();  

### Variables
**attached_camera** - _Main camera_  
**max_depth** - _Default max depth of the tree_  
**max_nodes** - _Maximum nodes to store [Calculate VRAM as: (_max_nodes_ * 16Bytes)]_  
**emmissive_intensity** - _Emissive lighting intensity_  
**shadow_strength** - _Strength of shadows_  
**occlusion_gain** - _Ambiant occlusion gain_  
**gi_area_world_size** - _World space axis length of GI area_  

### Properties  (Read-Only)  
NKLI.Nigiri.SVO.Tree.**MaxDepth** _- Default, max tree depth_  
NKLI.Nigiri.SVO.Tree.**RAM_Usage** _- Estimation of allocated RAM_  
NKLI.Nigiri.SVO.Tree.**VRAM_Usage** _- Estimation of allocated VRAM_  
NKLI.Nigiri.SVO.Tree.**Runtime_Thread_Split** _- Execution time of node split worker thread_  
NKLI.Nigiri.SVO.Tree.**Runtime_Thread_Mipmap** _- Execution time of node mipmap worker thread_  
NKLI.Nigiri.SVO.Tree.**Buffer_SVO_ByteLength** _- Byte length of SVO buffer_  
NKLI.Nigiri.SVO.Tree.**SplitQueueMaxLength** _- Current size of split queue buffer_  
NKLI.Nigiri.SVO.Tree.**MipmapQueueMaxLength** _- Current size of the mipmap queue buffer_  
NKLI.Nigiri.SVO.Tree.**SplitQueueSparseCount** _- Number of node splits waiting to be processed_  
NKLI.Nigiri.SVO.Tree.**MipmapQueueSparseCount** _- Number of mipmaps waiting to be processed_  
NKLI.Nigiri.SVO.Tree.**AbleToSplit** _- Are there nodes waiting to be processed?_  
NKLI.Nigiri.SVO.Tree.**AbleToMipmap** _- Are there mipmaps waiting to be processed?_  
NKLI.Nigiri.SVO.Voxelizer.**SVO_Tree** _- Bound SVO Tree_  
NKLI.Nigiri.SVO.Voxelizer.**Emissive_Intensity** _- Emissive lighting intensity_  
NKLI.Nigiri.SVO.Voxelizer.**Shadow_Strength** _- Strength of shadows_  
NKLI.Nigiri.SVO.Voxelizer.**Occlusion_Gain** _- Ambiant occlusion gain_  
NKLI.Nigiri.SVO.Voxelizer.**GI_Area_Size** _- World space axis length of GI area_  

### Properties  (Read-Write)  
NKLI.Nigiri.SVO.Voxelizer.**Debug_Filtering** _- Enable debug visualisation of mipmap filtering_  

## API 
NKLI.Nigiri.SVO.Voxelizer.**UpdateParameters**(_emissiveIntensity_, _shadowStrength_, _occlusionGain_)
* Updates voxelisation parameters  
***
NKLI.Nigiri.SVO.Voxelizer.**VoxelizeScene**(sampleCount, [positionTexture](https://github.com/ninlilizi/Nigiri/wiki/Resource:-Position-Texture), lightingTexture, maskBuffer)  
* Voxelise scene using the input render textures and mask buffer  
***
NKLI.Nigiri.SVO.Voxelizer.**SplitNodes**()  
* Processes the node split queue  
***
NKLI.Nigiri.SVO.Voxelizer.**MipmapNodes**()  
* Processes the node mipmap queue 
***
NKLI.Nigiri.SVO.Tree.**SetSplitQueue**(_splitQueue)  
* Submit custom split queue  
**_splitQueue** _- Byte array of uint32 offset values. Position zero denotes number of items_  
(Size of array must equal _NKLI.Nigiri.SVO.Tree.SplitQueueMaxLength_)  
***
NKLI.Nigiri.SVO.Tree.**SetMipMapQueue**(_mipmapQueue)  
* Submit custom mipmap queue  
**_mipmapQueue** _- Byte array of uint32 offset values. Position zero denotes number of items_  
(Size of array must equal _NKLI.Nigiri.SVO.Tree.MipmapQueueMaxLength_)  
***
NKLI.Nigiri.SVO.Tree.**ResumeMipmapWorker**()  
* Mipmap worker thread automatically suspends when it's finished processing a queue to  
allow for it's output to be processed by the GPU. Calling this function will signal  
the thread to look for a new queue to repeat the cycle.  
_(This is normally handled automatically if using the attached voxelization function)_  
***
NKLI.Nigiri.SVO.Tree.**SuspendWorkers**()  
* Suspend all worker threads  
This is useful if you want to freeze the SVO for a period to save GPU time  
NOTE: Calling NKLI.Nigiri.SVO.Voxelizer.VoxelizeScene() will unfreeze workers automatically.  
***
NKLI.Nigiri.SVO.Tree.**ResumeWorkers**()  
* Resume all worker threads  
This is useful if you want to freeze the SVO for a period to save GPU time  
NOTE: Calling NKLI.Nigiri.SVO.Voxelizer.VoxelizeScene() will unfreeze workers automatically.  


## Resources
* [SVO Traversal Node](https://github.com/ninlilizi/Nigiri/wiki/Resource:-TraversalNode) - Stores the Sparse Octree traversal data.  


## Required files  

### C#  
[Scripts/NKLI.Nigiri.SVO.Tree.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.Tree.cs)  
[Scripts/NKLI.Nigiri.SVO.Helpers.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.Helpers.cs)  
[Scripts/NKLI.Nigiri.SVO.SVONode.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.SVONode.cs)  
[Scripts/NKLI.Nigiri.SVO.TraversalNode.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.TraversalNode.cs)  
[Scripts/NKLI.Nigiri.SVO.Voxelizer.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.Voxelizer.cs)  
[Scripts/NKLI.Nigiri.SVO.TestUnitHooks.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.SVO.TestUnitHooks.cs)  
[Scripts/NKLI.Nigiri.Helpers.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.Helpers.cs)  
[Scripts/NKLI.Nigiri.Tools.MainThreadDispatcher.cs](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Scripts/NKLI.Nigiri.Tools.MainThreadDispatcher.cs)  

### Shaders 
[Resources/NKLI_Nigiri_SVOVoxelizer.compute](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOVoxelizer.compute)  
[Resources/NKLI_Nigiri_SVOVoxelizer_Functions.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOVoxelizer_Functions.cginc)  
[Resources/NKLI_Nigiri_SVOSplitter.compute](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOSplitter.compute)  
[Resources/NKLI_Nigiri_SVOMipmapper.compute](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOMipmapper.compute)  
[Resources/NKLI_Nigiri_SVONode.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVONode.cginc)  
[Resources/NKLI_Nigiri_SVOTraversalNode.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_SVOTraversalNode.cginc)  
[Resources/NKLI_Nigiri_MortonOrder2D.cginc](https://github.com/ninlilizi/Nigiri/blob/Experimental---Sparse-Voxel-Octree/Resources/NKLI_Nigiri_MortonOrder2D.cginc)  