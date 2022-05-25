# AlphaToCoverage
**Description**  
This example shows how "alpha to coverage" masking method works comparing the other masking methods.  
<br/>
**Debug Menu**  
It has no control or menu.  
<br/>
**Test Cases (with expected results and screenshots)**  
![A2C_20200611](https://user-images.githubusercontent.com/79114701/170155658-815a6a57-86b0-4cba-b7dd-cf74e12c3f07.png)  
<br/>
It displays rotating three tiny foliage consists of two textured plates. The three differ with masking method.  The characteristics are from left to right:  
a. "Source Over"  
Antialiased. It seems to be nice at a glance, but near-far relationship between two textures is sometimes flipped.  
2. "Alpha Testing"  
Non-antialiased, and near-far relationship is correct.  
3. "Alpha Coverage"  
Antialiased, and near-far relationship is correct.  
<br/>
**Platform Support**  
It was checked with DX12 and Vulkan on Windows OS PC.  
It was not checked the other platform yet like macOS, iOS, and Android.  
<br/>



# AsyncCompute
**Description**  
This sample demostrates the use of async compute to render meshes with shadows and to apply a simple tonemapping post processing.  
In order to get better scheduling between graphic and compute work, the sample uses two scene textures, one from the previous frame and one from the current one. Tonemapping is applied to the previous frame scene image.  
The tonemapping scope runs on a compute shader in the compute queue. The average luminance calculation used for the tonemapping also runs in a compute shader in the compute queue.  
There's also a shadow generation and luminance map scopes.  
<br/>
![Async_compute_chart](https://user-images.githubusercontent.com/79114701/170346067-5f3211ef-1398-4501-9f4b-2366fc4c80d7.png)
<br/>
**Debug Menu**  
a. Enable/Disable async compute: it enables or disable running on a separate compute queue. The results should be the same when is on and off.  
b. Camera movement with the mouse.
<br/>  
**Test Cases (with expected results and screenshots)**
![AsyncCompute](https://user-images.githubusercontent.com/79114701/170156047-5ca863b3-9af1-43c6-a230-332e81b39c91.jpg)  
<br/>
**Platform Support:**  
DX12, Vulkan and Metal
<br/>
<br/>

# BindlessPrototype
**Description**  
Graphics APIs have limited support for Bindless resources by using extensions, however, very few hardware supports these extensions dedicated to Bindless resources. This sample explores a way to achieve bindless resources that is available for "most" hardware by allocating a StorageBuffer with a sizeable amount of Floats. This FloatBuffer (Float StorageBuffer) is attached to all drawcalls within the sample. Each allocated resource is allocated from the FloatBuffer, and returns a Handle, which acts as an offset within the Float StorageBuffer. This handle can be send to the shader via either a UniformBuffer or PushConstant.  
<br/>
All textures used in this sample are allocated in a TextureDescriptor array, and will be bound to all shaders used in this sample, similar to the FloatBuffer. This means that all textures are available for each drawcall.  
<br/>
**Screenshots**  
![BindlesPrototype](https://user-images.githubusercontent.com/79114701/170347082-f976dd8a-0e73-4323-9f3a-c643de71cd63.jpg)  
<br/>
With this approach, it's possible to create drawcalls with less binding, and makes it possible to generate drawcalls on the device, instead of the hosts.  
<br/>
There are some caveats with this approach:  
* Less efficient memory type: It relies on a StorageBuffer, rather then an UniformBuffer for its uniform data  
* Requires more use of registers due to more descriptors being bound  
* Still requires extensions (sampling from a DescriptorArray), but is supported by more hardware than the bindless extension  
* The index used to sample from a DescriptorArray needs to be uniform across all shader invocations. Varying indices is possible, but only with an additional extension.  



# Compute
**Description**
This sample test the functionality of dispatch pipeline.  
<br/>
It create a 2D Julia Fractal based on cosine and sine function of time.  
<br/>
The fractal is calculated in a graphics scope that runs a compute shader and feed the result to raster scope. Both scopes run on the graphics queue.  
<br/>
**Test Cases (with expected results and screenshots)**  
![computesmall](https://user-images.githubusercontent.com/79114701/170354638-14b20895-6b1c-4054-8dea-ca2cb0cc8974.gif)
<br/>

# CopyQueue

# DualSourceBlending

# IndirectRendering

# InputAssembly

# MSAA

# MultipleViews

# MultiRenderTarget

# MultiThread

# MultiViewportSwapchainComp...

# Queries

# Raytracing

# SphericalHarmonics

# Stencil

# Subpass

# Swapchain

# Texture

# Texture3d

# TextureArray

# TextureMap Testing 

# Triangle

# TriangleConstantBuffer
