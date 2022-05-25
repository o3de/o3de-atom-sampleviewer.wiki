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
                                                                Next / Previous Frame
                           +-------------------------------------<----------------------------------------+
                            |                                                                                                                    |
                            |          +----------------+             +-------------------+           +-------+      |        +------------------+
Graphics Queue +----->| LuminanceMap |---+      |ShadowGeneration|------>|Forward|-->+       |CopyToSwapchain|------> Present
                                       +----------------+     |       +-------------------+           +-------+              +-------+----------+
                                                                        |                                                                                             ^
                                                                        |                                                                                              |
                                                                        |       +-------------------+            +-------------+                  |
Compute Queue                                             +--->|LuminanceReduce|------->|Tonemapping|------------+
                                                                                +-------------------+            +-------------+
<br/>
**Debug Menu**
a. Enable/Disable async compute: it enables or disable running on a separate compute queue. The results should be the same when is on and off.
b. Camera movement with the mouse.
<br/>
Test Cases (with expected results and screenshots)  
![AsyncCompute](https://user-images.githubusercontent.com/79114701/170156047-5ca863b3-9af1-43c6-a230-332e81b39c91.jpg)  
<br/>
**Platform Support:**  
DX12, Vulkan and Metal
<br/>


# BindlessPrototype

# Compute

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
