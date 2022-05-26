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
<br/>
1. "Source Over"  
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
_**Note:**_ Gif above is a smaller, zoomed-in version of the actual sample output. This is due to wiki size limiataions.
<br/>  

# CopyQueue
This example demonstrates queued uploads of data to the GPU while something is rendering. In effect this tests the AsyncUploadQueue class in the RHI back-end implementations. The expected output is a textured quad where the texture is frequently replaced and the position of the quad frequently changes.  
<br/>
**Description**  
Different textures switching intermittently throughout time. The textures go from dark background with the red patterns to blue background with yellow patterns.  
<br/>  
**Test Cases (with expected results and screenshots)**  
<img width="1120" alt="Screen Shot 2020-06-02 at 1 54 04 PM" src="https://user-images.githubusercontent.com/79114701/170357604-e619b49d-b17d-4a6a-a602-752419802027.png">  
![CopyQueueRHISample](https://user-images.githubusercontent.com/79114701/170357622-e396fc05-1e42-46bc-a126-d5febd426b08.jpg)  
<br/>  



# DualSourceBlending
**Description**  
This sample test the functionality of dual source blending.  
It implement alpha blending with dual source blending mode.  
The blending factor is changing with sine function of time.  
<br/>
**Test Cases (with expected results and screenshots)**  
![dualSourceBlending](https://user-images.githubusercontent.com/79114701/170357828-7ddec0f1-1c69-46a6-8aee-9e6362a0e497.gif)  
<br/>


# IndirectRendering
**Description**
<br/>
This samples demonstrates the use of indirect rendering by rendering a group of triangles and squares that move through the screen. It can also apply culling to the primitives before sending the indirect commands.  
<br/>
It uses an indirect buffer that contains a list of commands to be executed by the GPU in an indirect manner.  
The commands are generated at initialization by the CPU. Each frame a compute shader culls the commands that are outside a designated area and the remaining commands are draw using indirect calls.  
<br/>

Depending on the capabilities of the platform the sample can run the following indirect commands:   
a) Inline Constants Command + Set Vertex View Command + Set Index View Command + Draw Indexed Command  
b) Draw Indexed command  
<br/>
Depending on capabilities, the samples may use a count buffer. The number of indirect draw calls is also determinate by device capabilities.  
<br/>
**Debug Menu**  
![IndirectRenderingSettings](https://user-images.githubusercontent.com/79114701/170358042-48f438da-1908-4d19-be71-8fa8c53f9154.jpg)  
The sample has two user control variables:  
a) The cull offset. This increase or decrease the width of the culling area.  
b) The number of primitives to render to render.  
<br/>
**Test Cases (with expected results and screenshots)**  
![IndirectRendering](https://user-images.githubusercontent.com/79114701/170358205-a8beec00-d562-4910-9275-abbc0797bc6c.jpg)  
<br/>


# InputAssembly
**Description**  
This samples shows how to handle vertex buffer generation on a compute shader and how to properly declare shader inputs. There's 2 scopes in this sample, one runs a compute shader that is in charge of generating and animating the vertices of a 2D hexagon. The second scope is in charge of drawing the previously generated hexagon vertex buffer.  
<br/>  
**Test Cases (with expected results and screenshots)**  
Look for Rotating hexagons like the screenshot below. Both the hexagons should be rotating around the y-axis.  
![image2021-2-26_11-57-24](https://user-images.githubusercontent.com/79114701/170358372-727f939d-d707-42b2-a12e-1188e3abaed7.png)
<br/>  



# MSAA
**Description**
This sample test rendering a simple triangle to a MSAA texture using different settings and resolving it to non MSAA swapchan image for presentation.  
<br/>
The example cycles through the following modes when detecting a mouse click:  
1 - 2xMSAA  
2 - 4xMSAA  
3 - 4xMSAA with custom sample positions  
4 - 4xMSAA with custom resolve using a shader  
5 - No MSAA  
<br/>
**Debug Menu**  
<br/>
Left mouse click to cycle through the MSAA modes.  
<br/>
Test Cases (with expected results and screenshots)  
<br/>
1 - 2xMSAA  
![2xMSAA](https://user-images.githubusercontent.com/79114701/170358601-5a0cd2ec-29c5-4e57-ab6a-7d953598daec.jpg)  
<br/>
2 - 4xMSAA  
![4xMSAA](https://user-images.githubusercontent.com/79114701/170358661-3025b6fd-bea3-45d9-b3ba-0133cfaac1cf.jpg)  
<br/>
3 - 4xMSAA with custom sample positions  
![4xMSAACustomPositions](https://user-images.githubusercontent.com/79114701/170358701-19537b59-7c57-436a-9252-6360a9b95506.jpg)  
<br/>
4 - 4xMSAA with custom resolve using a shader  
![4xMSAACustomResolve](https://user-images.githubusercontent.com/79114701/170358784-8f6b9449-1c53-4353-a53b-94e36edbecac.jpg)  
<br/>
5 - No MSAA  
![NoMSAA](https://user-images.githubusercontent.com/79114701/170358838-5d7feac4-6c01-4767-aafc-3435e38d7275.jpg)
![4xMSAACustomResolve](https://user-images.githubusercontent.com/79114701/170358784-8f6b9449-1c53-4353-a53b-94e36edbecac.jpg)  
<br/>
_**Platform Support:**_  
DX12, Vulkan and Metal  
<br/>
Available options depend on the device capabilities:  
4x MSAA with custom position is only supported on DX12 devices with Windows 10 Creators Update. On Vulkan you need the extension VK_EXT_sample_locations  
<br/>

# MultipleViews
**Description**  
The purpose of this sample is to test multiple views by rendering a simple shadow mapped scene.  
<br/>
**Debug Menu**  
There are no controls or menu.  
<br/>
**Test Cases**  
![MultipleViews](https://user-images.githubusercontent.com/79114701/170359129-af97065d-d941-4c3b-860f-d75f9c1df49d.gif)  
The scene is a red plane with a blue cube sitting on it. There are 2 views of the scene: the main (aka camera) view and the light view. The light view casts a shadow of the blue cube onto the red plane, the shadow is then visible in the main view.  
<br/>
_**Metrics**_  
No specific metrics.  
<br/>
_**Automation**_  
No automation.  
<br/>
_**Platform Support**_  
Should be supported on all platforms.  
<br/>  



# MultiRenderTarget
**Description**  
This sample test the functionality of multiple render target.  
<br/>
It render in 2 scope.  
<br/>
The first scope render to 3 render target each has 4, 2 and 1 channel, with cosine and sine function of time.  
<br/>
The second scope merge them and render to screen.  
<br/>
**Test Cases (with expected results and screenshots)**  
The order is Red->Green->Blue->Black  
![rgb](https://user-images.githubusercontent.com/79114701/170359351-100cbb7e-f345-429d-a5d1-5b0652365091.gif)  
<br/>  

# MultiThread
**Description**
The purpose of this sample is to test support for multi-threaded command lists and evaluate performance numbers to ensure parallelization by the frame scheduler.  
<br/>
**Debug Menu**  
There are no controls or menu.  
<br/>
**Test Cases**  
![MultiThreadSmall](https://user-images.githubusercontent.com/79114701/170360109-7efc599c-06b7-4ff5-a002-130783ff6c4a.gif)  
<br/>
There is one red cube rendered multiple times over multiple command lists with thousands of draw calls with a total of a million plus polygons. Each cube is rotating in place.  
<br/>
**Metrics**  
No specific metrics.  
<br/>
**Automation**  
No automation.  
<br/>
**Platform Support**  
Should be supported on all platforms.  
<br/>  

# MultiViewportSwapchainComp...  
**Description**  
Two window panes switching different colors intermittently. Second window pane is smaller than the parent window pane.  
<br/>
**Debug Menu**  
RHI/MultiViewportSwapchainComponent  
<br/>
**Test Cases (with expected results and screenshots)**  
![MultiViewRHISample](https://user-images.githubusercontent.com/79114701/170360385-6c7e7dcc-1c26-49a5-b3b2-c03a95740497.jpg)  
<br/>
![MultiViewRHISample2](https://user-images.githubusercontent.com/79114701/170360395-a34d51c2-a721-4628-8eea-321b7c8aef7f.jpg)  
<br/>  


# Queries
**Description**  
This sample tests the use of QueryPools for occlusion queries, predication, timestamp information and pipeline statistics. Three quads are rendered in the following order:  
<br/>
**A.** Red quad in the back that may be occluded.  
**B.** White semi transparent quad in the front that may occlude the one in the back and it moves side to side (it's transparent to be able to see if the red quad is being render).  
**C.** Bounding box quad that represent the first quad. This quad doesn't write to the rendertargets and is used to write to the current occlusion query.  
<br/>
A bounding box quad that represent the first quad. This quad doesn't write to the rendertargets and is used to write to the current occlusion query.  
Predication is available for platforms that support it. A separate scope is in charge of copying the data from the QueryPool to a buffer that is used later for predication.  
<br/>
The red back quad should not be render when the front white semi transparent quad is occluding it.  
<br/>
**Debug Menu**  
The following options are available:  
<br/>

_**Type:**_ The mode to use (both modes should have the same result)
- Occlusion: This is a query to check if the quad is being occluded.
- Predication: This use a predication query to decides to render the quad.

_**Enable Precision occlusion (if supported):**_ this will show how many fragments of the red quad are not being occluded. It should be 0 when the red quad is fully occluded. This option is only available when mode is occlusion.  
<br/>
![queries_precision_occlusion](https://user-images.githubusercontent.com/79114701/170360799-33a530f6-149f-41a4-bc92-6f41ca8c4a43.jpg)  
<br/>
Enable Timestamp queries (if supported): this will show the time in nanoseconds that the whole drawing process takes. It should be smaller when the red quad is occluded.  
![queries_timestamp](https://user-images.githubusercontent.com/79114701/170360838-b9305322-dd5a-4e93-a4d4-80d87bcbdd06.jpg)  
<br/>
Enable Statistics queries (if supported): this will show a list of statistics of drawing the red quad. All values should be 0 when the red quad is occluded.  
![queries_pipeline](https://user-images.githubusercontent.com/79114701/170360903-6b8677ea-ed71-4bd9-affc-5a4d4fa2de0b.png)  
<br/>
**Test Cases (with expected results and screenshots)**  
Fully occluded quad  
![query_occluded](https://user-images.githubusercontent.com/79114701/170360991-59f47029-3bc7-4405-95c0-efc4437b2bbe.jpg)  
<br/>
Partially occluded quad.  
![queries_no_occluded](https://user-images.githubusercontent.com/79114701/170361035-e59850c7-cd77-4e68-b048-c93acb0d84f2.jpg)  
<br/>
**Platform Support:**  
<br/>
DX12 supports all modes and queries.  
<br/>
Vulkan support occlusion mode, and predication is supported if the VK_EXT_conditional_rendering extension is available. Precision, Timestamp and Statistics query support depends on the device.  
<br/>
Metal supports occlusion mode only. Precision, Timestamp and Statistics query support depends on the device.  
<br/>  



# Raytracing
**Description**  
The RHI Raytracing sample demonstrates a raytracing operation against a simple scene using the RHI ray tracing abstraction classes.  The scene consists of three triangles and one rectangle, rotating in different directions around a centerpoint.  
<br/>  
![RayTracing Sample](https://user-images.githubusercontent.com/79114701/170361221-d7c2a683-10d9-4ca2-9133-75e7b2034622.png)  
<br/>
There are two **closesthit** shaders used in the sample.  The first is a solid color shader, which is applied to the rectangle and one of the triangles.  The second is a gradient shader, which is applied to the two remaining triangles.  The **miss** shader simply returns the gray background color.  
<br/>  

# SphericalHarmonics  
**Description**  
This example demonstrates a range of functionalities provided by spherical harmonics (SH) library to generate and manipulate SH coefficient set, which consists two modes to visualize the coefficient set itself and show a live example of using them to encode/decode low frequency signal at run time separately, namely Demo mode (displayed by default when activated) and Render mode. It contains a single image attachment as virtual screen. The sphere used in two modes is nevertheless analytical shape rendered by ray tracing.  
<br/>
**Debug Menu**  
![DemoModeDebugMenu](https://user-images.githubusercontent.com/79114701/170361400-d251f425-7442-4ac5-9aa4-c9b4477ecf63.png)  
<br/>
**Demo Mode:**  
**_Button "Switch to Render mode" :_** By clicking this button, example will switch to render mode and debug menu will be replaced with render mode menu, please see Render Mode section for more information.  
<br/>
_**Band L :**_ Band index of SH coefficients for demonstration, this number should be a non negative integer.  
<br/>
_**Order M :**_ Order of SH coefficients, this number should be both smaller or equal to L and greater or equal to -L, invalid number will be rejected and restored to last valid input.  
<br/>
_**Solver :**_  Change the solver used to generate SH coefficient set, each solver's name is composited by the algorithm it used + maximum band index it fully support (band index starts from 0 thus the number of supported band is band index + 1). E.g. poly3 solver use analytical polynomial solution to generate SH coefficients and is able to fully generate at most 4 band coefficients.  
<br/>
_Note:_ NaiveFull support at most L=64 full band generation and at most L=130 for band 0 generation, generally speaking the sum of L+M depends the upper limits of the solver, for naiveFull this number is 130. This limitation arise from maximum precision of 32bit float, thus noteworthy the library on cpu side (SphericalHarmonics.h) has much wider support range then it's AZSL version, due to the usage of double precision float.  
<br/>
_**Distortion :**_ Enables distortion for visualization, which means for each point on the sphere it's radius will be scaled by the magnitude of SH coefficient it represents. A comparison between distortion enable / disable is included in the Test Cases section  
<br/>
![RenderModeDebugMenu](https://user-images.githubusercontent.com/79114701/170361854-26913ee4-5808-45d6-8c49-f3ded43cf961.png)  
<br/>  
**Render Mode:**  
_**Button "Switch to Demo mode" :**_ By clicking this button, example will switch to demo mode and debug menu will be replaced with demo mode menu, please see Demo Mode section for more information.  
<br/>
_**Coefficient set :**_ provide a number of prebaked SH coefficient sets that encode diffuse irradiance of an environment map identified by the set's name. E.g. Grace set can be used to lit the sphere with diffuse irradiance of "Grace Cathedral" map. Please refers to Test Cases section for a demonstration of different maps and their results.  
<br/>
_**Button "Enable Gamma Correction" :**_ enable/disable gamma correction for the rendered image, since reconstructed results from SH set are HDR value.  
<br/>
_**Set exposure :**_ set exposure for the tone mapper, as the raw image is HDR  
<br/>
_**Fake light SH set :**_ this section display the result of a special SH coefficients "fakeLight" computed at run time instead of prebaked for validation. Pressing Recompute  button will trigger a recomputation of coefficients, if the coefficients set list is set to fakeLight at the mean time the result displayed on the sphere will update progressively as well.  
<br/>
**Test Cases (with expected results and screenshots)**  
By clicking right mouse button and dragging around, the camera will move orbitally around the sphere. Scroll mouse scroll wheel to move camera further / closer.  
<br/>
_**Enable/disable distortion in demo mode:**_  
![DistortionOptionComparison](https://user-images.githubusercontent.com/79114701/170388375-efeef943-c9cf-4df1-872d-b4c64e2cb253.png)  
<br/>
_**Several examples of coefficient visualization result:**_  
![CoefficientVisualizationSample](https://user-images.githubusercontent.com/79114701/170388447-af6eb8b1-efbb-4d81-a11b-e39cbc2f09b6.png)  
<br/>
_**Prebaked coefficient set in render mode:**_  
![CoefficientSet](https://user-images.githubusercontent.com/79114701/170388471-54df0173-de96-42e4-8635-a9d9101f0352.png)  
<br/>
_**Fake light coefficient set in render mode:**_  
![fakeLightExample](https://user-images.githubusercontent.com/79114701/170388519-dd01d77b-0d29-435d-934f-a28a130fe560.png)
<br/>
_**Fake light rotation sample:**_  
![fakeLightRotation](https://user-images.githubusercontent.com/79114701/170388553-9ffabc55-d94d-48e6-9191-9b371531783c.gif)  
<br/>
<br/>
**Platform Support**  
Checked with DX12 on Windows PC.  
<br/>





# Stencil
**Description**
This sample test the functionality of stencil buffer. First it render all color triangles with stencil buffer set to 1. Then it render white triangles using different stencil comparison functions, with stencil reference set to 1.  
<br/>
The operation is:
<br/>
![Stencil_chart](https://user-images.githubusercontent.com/79114701/170531346-bdc9c584-988b-40d2-aa55-e23e926e3243.png)  
<br/>
_**Test Cases (with expected results and screenshots)**_  
From top left to bottom right: Never, Less, Equal, LessEqual, Greater, NotEqual, GreaterEqual, Always  
![image2020-6-2_20-58-26](https://user-images.githubusercontent.com/79114701/170531485-967b0fe4-18aa-4f1d-8a95-ffd46105ec5f.png)  
<br/>  
<br/>




# Subpass
**Description**  
Example that showcases the use of multiple Subpasses. This sample implements a simple deferred renderer with two subpasses.  
The first one is a Gbuffer pass that writes to 3 render targets: position, normal and albedo.  
The second pass is the composition one that reads from the 3 previous render targets (as subpassInputs) and then outputs the correct lighting of the scene to the swapchain.  
<br/>
**Debug Menu**
Debug camera control with mouse.
<br/>
**Test Cases (with expected results and screenshots)**  
![subpass](https://user-images.githubusercontent.com/79114701/170531842-bf6ddf3b-dafb-470c-8339-9e5cbd064bc1.jpg)  
<br/>
**Platform Support:**  
Vulkan only.
<br/>
<br/>


# Swapchain
**Description**  
The screen should animate between Red, Green, Blue colors. Below is a screenshot attached with the red color  
<br/>
**Test Cases (with expected results and screenshots)**  
![image2020-6-12_10-57-50](https://user-images.githubusercontent.com/79114701/170532202-7228fbec-3771-4a05-92d5-28d5908311dd.png)  
<br/>
<br/>



# Texture
**Description**  
This sample shows a quad with a texture on it.  
<br/>
**Debug Menu**  
_**UV Settings**_  
**a)** UV offset - Modify the slider here to apply an offset to the texture UVs. The texture should move left/right (left slider) or up/down (right slider) depending on the slider.  
**b)** UV scaling - Modify the slider here to apply a scale to the texture UVs.  
<br/>
_**Use Static Sampler**_  
If you uncheck that it will allow you to pick various sampler settings like Clamp, Wrap, Mirror, Border, MirrorOnce. These settings are self explanatory in the sense that Clamp will clamp the uvs, Wrap will wrap them, e tc. Try and pick one setting and play with the uv offset sliders to ensure they are all working.  
<br/>
_**Test Cases (with expected results and screenshots)**_  
![image2020-6-12_10-46-12](https://user-images.githubusercontent.com/79114701/170532946-ca678667-4163-447c-8c20-44dcd5781e6d.png)  
<br/>
<br/>


# Texture3d
**Description**  
The Texture3d sample will test the RHI support for 3D images. Atom's RHI consists of two structures to represent images, _**Image**_ and _**StreamingImage**_. This sample specifically tests the 3D image support for the _**Image**_ structure.  
<br/>
This sample has a list of bullets, which represent the image that displayed in the middle. The image will change according to which bullet is selected.  
<br/>
**Test Cases**  
![texture3d_high](https://user-images.githubusercontent.com/79114701/170533238-e07abf34-6680-433f-9ac8-698e8d8e2e4d.gif)  
<br/>
**Platform Support**  
Vulkan, DX12 (Need to confirm more platforms)  
<br/>  


# TextureArray
**Description**  
The TextureArray sample will test the RHI support for image array descriptors, and sampling them with an uniform index,  which is set by the host. The sample will cycle through 8 textures in a fixed interval and repeats when it reaches the 8th image.  
<br/>
**Test Cases**  
![texturearray_high](https://user-images.githubusercontent.com/79114701/170533447-7d19f06b-2451-463a-8579-a9aa7d0b7920.gif)  
<br/>
**Platform Support**
Vulkan, DX12 (Need to confirm more platforms)  
<br/>  



# TextureMap Testing 
**Description**  
All Texture Type functionality testing:  
<br/> 
Texture1D  
Texture1DArray    
Texture2DArray  
TextureCube  
TextureCubeArray  
Texture3D  
<br/> 
First it render to different type of texture, with sine function of time. Then it sample from each texture and render to screen.  
<br/>
**Test Cases (with expected results and screenshots)**  
From left to right: 1d, 1d array, 2d array, cubemap, cubemp array, 3d  
![cubemap](https://user-images.githubusercontent.com/79114701/170533883-b99d383b-330d-45a4-bc9b-f789dfa8936c.gif)  
<br/>  


# Triangle
**Description**  
This sample renders and animates a triangle on screen  
<br/>
**Test Cases (with expected results and screenshots)**  
![image2020-6-12_10-39-41](https://user-images.githubusercontent.com/79114701/170534076-72744484-9f5b-4494-8f42-1067691a0746.png)  
<br/>  

# TriangleConstantBuffer
**Description**  
All the triangles on screen should be animating in a wavy manner.  
<br/>
**Test Cases (with expected results and screenshots)**  
![image2020-6-12_10-43-59](https://user-images.githubusercontent.com/79114701/170534231-243eeb6c-76dd-4a42-a230-4697116ba78b.png)  
<br/>  
