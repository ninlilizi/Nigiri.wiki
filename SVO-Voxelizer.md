## Usage

### Instantiation  
> // Instantiate SVO Tree  
> **SVO** = ScriptableObject.CreateInstance<NKLI.Nigiri.SVO.Tree>();  
> **SVO**.Create(_attached_camera_, _max_depth_, _max_nodes_, _split_queue_length_, _mipmap_queue_length_);  
>
> // Instantiate voxelizer  
> **voxelizer** = new NKLI.Nigiri.SVO.Voxelizer(**SVO**, _emmissive_intensity_, _shadow_strength_, _occlusion_gain_, _gi_area_world_size_, _max_depth_);  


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
> **voxelizer**.VoxelizeScene(_sample_count, _position_texture_, _lighting_texture_, _lighting_texture2_, _mask_buffer_);  
>
> // Split nodes  
> **voxelizer**.SplitNodes();  


## API  
### Properties  (Read-Only)  
NKLI.Nigiri.SVO.Tree.**MaxDepth** _- Default, max tree depth_  
NKLI.Nigiri.SVO.Tree.**RAM_Usage** _- Estimation of allocated RAM_  
NKLI.Nigiri.SVO.Tree.**VRAM_Usage** _- Estimation of allocated VRAM_  
NKLI.Nigiri.SVO.Tree.**Runtime_Thread_NodeSplit** _- Execution time of node split worker thread_  
NKLI.Nigiri.SVO.Tree.**Runtime_Thread_NodeMipmap** _- Execution time of node mipmap worker thread_  


## Required files  

### C#  
Scripts/NKLI.Nigiri.SVO.cs  
Scripts/NKLI.Nigiri.SVO.Helpers.cs  
Scripts/NKLI.Nigiri.SVO.SVONode.cs  
Scripts/NKLI.Nigiri.SVO.Voxelizer.cs  
Scripts/NKLI.Nigiri.Helpers.cs  
Scripts/NKLI.Nigiri.Tools.MainThreadDispatcher.cs  

### Shaders 
Resources/NKLI_Nigiri_SVOVoxelizer.compute  
Resources/NKLI_Nigiri_SVOVoxelizer_Functions.cginc  
Resources/NKLI_Nigiri_SVOSplitter.compute  
Resources/NKLI_Nigiri_SVOMipmapper.compute  
Resources/NKLI_Nigiri_SVONode.cginc  
Resources/NKLI_Nigiri_MortonOrder2D.cginc  