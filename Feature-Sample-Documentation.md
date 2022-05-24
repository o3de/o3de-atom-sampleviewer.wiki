# AreaLights

**Description**
Atom has several different area light types available. Area lights provide a more realistic lighting result than purely punctual lights.

* _**Spherical Light**_ - Light being emitted from a sphere of some radius  
* _**Disk Light**_ - Light emitted from a arbitrarily oriented 2D circle of some radius. Can emit from one side or both.  
* **_Capsule Light_** - Light emitted from a tube/cylinder with spherical end-caps. Controlled by end points plus a radius.  
* _**Quad Light**_ - Light emitted from an  arbitrarily oriented 2D rectangle of some width and height. Can emit from one side or both. Quad lights have two rendering methods - a cheap approximation, and a more expensive and accurate version using linearly transformed cosines.  

The area light sample allows you to setup a light and test it against any model and material. Multiple instances can quickly be created to test against a variety of metalness and roughness values since these impact the lighting result the most.
![image2020-12-9_14-42-10](https://user-images.githubusercontent.com/79114701/168164054-0e24a05d-8730-4ff7-a3a2-5ce7b3128fca.png)

Sample Menu:  
<br/>
**Mesh Settings**  
![image2020-12-9_14-43-27](https://user-images.githubusercontent.com/79114701/168164154-585cccbc-6e5a-4fd1-87ad-3b41d458200b.png)  
_**Count**_ - Allows up to 10 instances of the mesh to be shown side-by-side  
_**Roughness**_ - overrides the roughness value of the material. When Count is > 1, then a min and maximum roughness can be set to vary roughness on each instance.  
_**Metallic**_ - overrides the metallic value of the material. When Count is > 1, then a min and maximum metallic can be set to vary metallic on each instance.  
<br/>
**Light Settings**  
![image2020-12-9_14-43-57](https://user-images.githubusercontent.com/79114701/168164349-dc15734c-0881-4dd2-8811-1b4960adb409.png)  
_**Validate**_ - This turns on validation for the area light, swapping out the normal algorithm for the light with hundreds of point lights on the surface of the light. This creates a very accurate (and expensive) result that the regular area light can be compared against. Keep in mind this doesn't work well against very smooth surfaces where each individual point light on the area light's surface can be discerned in the specular result.  
_**Light Type**_ - Choose the type of area light to test.  
_**Lumens**_ - The brightness of the light in lumens.  
_**Color**_ - The color of the light. Acts as a mask against the total intensity in lumens.  
_**Position Offset**_ - The light is by default placed slightly above the mesh, but this can be offset here.  
<br/>
**Point Type (Spherical)**  
![image2020-12-9_14-44-30](https://user-images.githubusercontent.com/79114701/168164511-85dbdda3-c2be-4e08-a0e1-62b6185860d8.png)  
_**Radius**_ - The radius of the sphere.
<br/>

**Disk Type**  
![image2020-12-9_14-45-37](https://user-images.githubusercontent.com/79114701/168164628-5a960c21-e7dd-4886-90a2-6ef7d3129719.png)
_**X Rotation**_ - Rotation on the x axis.  
_**Y Rotation**_ - Rotation on the y axis.  
_**Radius**_ - Radius of the disk  
_**Emit Both Directions**_ - if light is emitted from both sides of the disk. If turned on, then the total lumens output is actually double to keep the light from changing brightness when this is turned on or off.  
<br/>
**Capsule Type**  
![image2020-12-9_14-46-1](https://user-images.githubusercontent.com/79114701/168164914-ae56c75d-4485-4ecc-8477-20e5ad02d528.png)  
_**X Rotation**_ - Rotation on the x axis.  
_**Y Rotation**_ - Rotation on the y axis.  
_**Radius**_ - Radius of the capsule  
_**Height**_ - The distance between the end points of the capsule.
<br/>  
**Quad Type**  
![image2020-12-9_14-46-25](https://user-images.githubusercontent.com/79114701/168167598-74448557-ba94-4afe-bd6c-a7b3deee36a2.png)  
_**X Rotation**_ - Rotation on the x axis.  
_**Y Rotation**_ - Rotation on the y axis.  
_**Z Rotation**_ - Rotation on the z axis.  
_**Quad Dimensions**_ - The width and height of the quad  
_**Use Fast Approximation**_ - whether to use high quality linearly transformed cosign quad lights, or a faster approximation that yields a less accurate result.  
_**Emit Both Directions**_ - if light is emitted from both sides of the quad. If turned on, then the total lumens output is actually double to keep the light from changing brightness when this is turned on or off.  
<br/>
**MultiScattering**  
Override multiscattering on the material to be on or off. (this really should be moved to mesh settings)  
<br/>
**Reveal Sidebar**  
![image2020-12-9_14-39-53](https://user-images.githubusercontent.com/79114701/168167882-bed4ec84-4ea3-4476-a95b-75641596b593.png)  
The "Reveal Sidebar" button the top-left opens a sidebar that allows the material and model to be chosen. By default, a sphere with the illuminant material is used.  
<br/> 

# Bloom
**Description**  
This example demonstrates the basic functionality of bloom post processing component.  

**Debug Menu**  
![Capturebsa](https://user-images.githubusercontent.com/79114701/168172818-81b25956-7bed-4a3f-a366-1f45484b24d5.png)  
<br/>
**Test Cases**  
Bloom disabled:  
![Capturebs](https://user-images.githubusercontent.com/79114701/168174004-5f2ae24e-6c29-46e2-993b-3fb087940f30.PNG)  
<br/>
Bloom enabled:
![Capturebs2](https://user-images.githubusercontent.com/79114701/168174097-612db8f8-eba6-40cd-b122-c694c11e0b7f.PNG)  
<br/>


# Checkerboard
**Description**  
The RPI Checkerboard example is for demonstrating how to setup passes for a checkerboard render pipeline. The sample doesn't have the best quality the checkerboard rendering can achieve.  
<br/>
**Screenshot**
<br/>
![image2020-8-31_16-53-59](https://user-images.githubusercontent.com/79114701/168175485-5b5de283-fafd-47f9-9f1c-bdf29f2d2d34.png)
<br/>  
The checkerboard render pipeline was modified from MainPipeline with several changes:  
* The raster passes which output multi-sample render targets, such as ForwardMSAA and DepthMSAA, are replaced by the passes which creates two attachment images which one for even frame and another one for odd frame.  
* A customized raster pass called CheckerboardPass was added to have the ability to maintain two render targets for one pass attachment and switch them between frames.  
* There is a new customized checkerboard resolve pass (a compute pass) and it resolves render targets which come from both current frame and last frame.    
<br/>  



# DepthOfField

**Description**  
This example shows depth of field in a simple scene.  
<br/>  

**Debug Menu**  
You can check the details of each parameters here.  
NW: Will add this info later, after I get all the other pages in.  
<br/>
_**Enable Debug Color**_  
Enable coloring to see Depth of Field level. Allows to visualize the position of elements of the scene versus relative to the focus point.  
<br/>
Red - Back large blur  
Orange - Back middle blur  
Yellow - Back small blur  
Green - On focus  
Blue green - Front small blur  
Blue - Front middle blur  
Purple - Front large blur  
<br/>  
**Test Cases (with expected results and screenshots)**  
Check if Depth of Field is working work  
Open RPI/DepthOfField sample in the Base Viewer. This screen should be displayed.  
<br/>
![DOF_BaseViewer_1](https://user-images.githubusercontent.com/79114701/170110721-d7d1fb01-991b-4701-8443-814984262e5a.jpg)  
Check if Depth of Field is working.  
Make sure 'Enabled Depth of Field' is enabled.  
Then check 'Enabled Debug Color'.  
This figure should be displayed.  
![DOF_BaseViewer_3](https://user-images.githubusercontent.com/79114701/170110771-db3d5012-21cc-4d05-b386-122c819b3d2b.jpg)  
If the debug color does not change, Depth of Field is not running.  
If the debug color changes but there is no blur, The processing might have a issue. To confirm, check if there are any changes by modifying Aperture F or other parameters.  
<br/>
_**Check Depth of Field enable/disable switching  **_
This figure should be displayed when 'Enabled Depth of Field' is unchecked.  
![DOF_BaseViewer_2](https://user-images.githubusercontent.com/79114701/170110953-dce708b9-29f7-4192-8d16-fad8d3bd0037.jpg)  
<br/>  
_**Quality Level**_  
Check that the blur changes.  
The larger the value, the better the quality and the lower the performance.  
<br/> 
The figure shows Quality Level = 0 (left) and 1 (right).  
![DOF_BaseViewer_4](https://user-images.githubusercontent.com/79114701/170111082-0b4aa4d6-70f2-44df-8bbb-7a65a771e7f9.jpg)  
![DOF_BaseViewer_1](https://user-images.githubusercontent.com/79114701/170111107-00fea45a-c4e4-44e8-ac1c-cbbc30a8e2f6.jpg)  
<br/>
**Aperture F**  
Check that the blur size changes when modifying the Aperture F value.  
<br/>
The figure shows Aperture F = 0.0, 0.5 and 1.0.  
![DOF_BaseViewer_7](https://user-images.githubusercontent.com/79114701/170111387-93358d5d-6a6e-4a11-a8b9-96bab55b2619.jpg)  
![DOF_BaseViewer_1](https://user-images.githubusercontent.com/79114701/170111406-9bc5598c-1808-4638-a87d-5296eccd002e.jpg)  
![DOF_BaseViewer_5](https://user-images.githubusercontent.com/79114701/170111417-235629c3-ed24-4d91-913e-658ff7ff236d.jpg)  
<br/>
The figure shows Aperture F = 0.0, 0.5 and 1.0 when debug color is enabled.  
![DOF_BaseViewer_8](https://user-images.githubusercontent.com/79114701/170111473-5d16290f-2ed5-4d14-9987-499ebd742c04.jpg)  
![DOF_BaseViewer_3](https://user-images.githubusercontent.com/79114701/170111494-1bf27142-d93d-41da-9cc1-6e747918c196.jpg)  
![DOF_BaseViewer_6](https://user-images.githubusercontent.com/79114701/170111502-9931a2d9-583d-4c0f-90e9-fed0e24ac7c6.jpg)  
<br/>
_**Focus Distance**_  
Check that the focus distance changes.  
To perform this test, make sure that 'Enabled Auto Focus' is Disabled.  
<br/>
The figure shows the change in Focus Distance from foreground to background.  
![DOF_BaseViewer_10](https://user-images.githubusercontent.com/79114701/170111631-ad9abda9-0b91-4e57-a317-4ca42f7367ac.jpg)  
![DOF_BaseViewer_14](https://user-images.githubusercontent.com/79114701/170111646-078a3389-ed91-41a2-9919-76db3b7a139c.jpg)  
![DOF_BaseViewer_3](https://user-images.githubusercontent.com/79114701/170111657-1b60db34-3d28-452f-9713-8b8f8914ec4e.jpg)  
![DOF_BaseViewer_9](https://user-images.githubusercontent.com/79114701/170111711-f7d5ea73-3e5c-4540-9990-2863b92e6ddf.jpg)
<br/>
_**Auto focus**_  
Check 'Enabled Auto Focus'.  
Change the 'Screen Position' and check the focus change to the targeted position.  
The 'Screen Position' value [0,0] correspond to the upper left corner of the screen and [1,1] to the lower right.  
<br/>
Check that the focus changes as you move the camera. The camera can be moved by right-click and drag.  
<br/>
The screen shots below show sample images for  Screen Position = [0.0, 0.5], [0.5, 0.5], and [1.0, 0.5].  
![DOF_BaseViewer_12](https://user-images.githubusercontent.com/79114701/170111891-3e1182da-e677-4bf4-a65f-0b2d77a911df.jpg)  
![DOF_BaseViewer_11](https://user-images.githubusercontent.com/79114701/170111980-3b911ec6-7c43-44ff-9aae-75e71920f49e.jpg)  
![DOF_BaseViewer_13](https://user-images.githubusercontent.com/79114701/170112003-2d94fd7f-5103-4b74-9756-5ad0fc846b0b.jpg)  
<br/>
_**Auto focus parameters**_  
Check if the parameters for auto focus works properly.  
<br/>
_Sensitivity_  
Higher value is more responsive.  
Lower value require a greater difference in depth before refocusing.  
When the value is 1.0, auto focus continuously refreshes.  
Even if the value is 0.0, focus works if there is a big difference.  
<br/>
The movie shows the behavior when the sensitivity is changed. If the delay is 0, you can easily check.  
<br/>
https://user-images.githubusercontent.com/79114701/170112391-e9cd66e4-1953-46e4-bb34-995eeb395b49.mp4  
<br/>
_Speed_  
The larger the value, the faster the focus speed. When 0, focus does not update.  
<br/>  
_Delay_  
The value is delay time for focus to shift from one target to another. The unit is in seconds.  
<br/>


# DiffuseGI
**Description**  
The DiffuseGI sample demonstrates Atom's real-time Diffuse Global Illumination system.  
<br/>
Diffuse Global Illumination in Atom uses ray-traced light probes to determine the lighting environment at regular intervals in the scene.  Each probe casts hundreds of rays from its position into the scene to compute its total irradiance.  
<br/>
The sample consists of two scenes: Cornell Box and Bistro.  
![DiffuseGI Sample Cornell Box](https://user-images.githubusercontent.com/79114701/170112754-52a87e69-f0c8-45c0-94b8-8441dacf214d.png)  
![DiffuseGI Sample Bistro](https://user-images.githubusercontent.com/79114701/170112783-e2fede4a-331f-4092-a5d3-b0dfe3f2c64b.png)  
<br/>
The sample has a number of controls for adjusting the diffuse probes and lights in the scene.  
![DiffuseGI Sample Sidebar](https://user-images.githubusercontent.com/79114701/170112834-81bf90fd-bdd3-43c1-a747-8149d4ee5437.png)  
<br/>
**_Scene_ **- This controls the currently displayed scene in the sample, either Cornell Box or Bistro.  
<br/>
**_Enable Diffuse GI_** - Enables or Disables the diffuse global illumination.  When disabled the scene will be rendered with direct lights only.
<br/> 
**_Diffuse GI Strength (not labeled)_** - The slider below the Enable Diffuse GI option provides a strength value for increasing or decreasing the contribution from diffuse global illumination to the scene.  
<br/>
**_View Bias and Normal Bias_** - Fine tuning adjustments for minimizing artifacts.  
<br/>
**_GI Shadows_** - Controls whether each ray from a probe casts a secondary ray toward each light to determine if it is occluded.  
<br/>
**_Grid Origin_** - Specifies the center position of the diffuse probe grid in the scene.  
<br/>
**_(Bistro Only) Directional Light_** - Controls the Pitch and Yaw of the directional light, which in turn controls the shadows, and the next two controls adjust the Color and Intensity of the light.  
<br/>
**_Point Light_** - Controls the position of the point light, and the next two controls adjust the Color and Intensity of the light.  
<br/>


# Exposure  
**Description**  
This example demonstrates the Exposure feature. The sample scene contains a single point light to produce an environment with varying levels of brightness.  
<br/>
**Debug Menu**  
![Debug_Menu 01](https://user-images.githubusercontent.com/79114701/170114001-d42dd2bb-d62b-44de-b5ce-81d34ccbeecd.png)  
<br/>  
The camera can be moved using WASDQE keys and the mouse.  
<br/>
The two main modes of operation are: using only manual exposure control, and using auto-exposure (while manual control can still be used for manual compensation).  
<br/>
**Test Cases**  
Manual control only. The exposure should not change due to changes in the scene being captured by the camera. For example, as the camera is moved from looking at a bright spot of the scene, to a dark, and vice versa, the exposure should remain consistent.  
![Main](https://user-images.githubusercontent.com/79114701/170114334-d2c51665-2480-4308-a469-98a2ebcd5e30.png)  
<br/>
When Manual Compensation is adjusted lower, the exposure of the scene should decrease and hence the rendered scene should appear darker.  
![EyeAdaptation_Off 02](https://user-images.githubusercontent.com/79114701/170114428-165ffee0-f8f7-4c03-a722-5f00f3282625.png)  
<br/>
When Manual Compensation is adjusted higher, the rendered scene should appear brighter.  
![EyeAdaptation_Off 01](https://user-images.githubusercontent.com/79114701/170114558-4eac6163-f8be-4e3a-b0b0-bb917a24af91.png)  
<br/>
It should also be possible to change the limits of the exposure by modifying the Minimum Exposure and Maximum Exposure sliders.  
<br/>
When Minimum Exposure is increased, the scene should get brighter.  
![Range Min 01](https://user-images.githubusercontent.com/79114701/170114641-e435bb78-3619-4b5a-88ce-53c5a3d8d7c9.png)  
<br/>
Likewise when Maximum Exposure is decreased, the scene should get darker.  
![Range Max 01](https://user-images.githubusercontent.com/79114701/170114712-faf0d094-f86b-42d4-b04f-cc9c7d8a22aa.png)  
<br/>
When Eye Adaptation is enabled, the exposure of the scene is adjusted based on the brightness of the scene captured by the camera.  
<br/>
When looking at a relatively unlit portion of the scene with Eye Adaption turned off, it should appear fairly dim.  
![EyeAdaptation_On 01](https://user-images.githubusercontent.com/79114701/170114818-97c9c36a-59b2-4689-b970-7151e100cabd.png)  
<br/>
When Eye Adaptation is enabled, the exposure value should gradually increase.  
![EyeAdaptation_On 02](https://user-images.githubusercontent.com/79114701/170114893-a070fc78-88e0-4f12-a1fa-ab7d04a03f55.png)  
Note than changes to Manual Compensation and Minimum and Maximum Exposure also affect the exposure value when Eye Adaptation is enabled.









# LightCulling

# Parallax

# Shadow

# ShadowedBistro

# SkinnedMesh

# SSAO

# SSR

# Tonemapping

# Transparency

