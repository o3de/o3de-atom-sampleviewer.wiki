# AreaLights

**Description**
Atom has several different area light types available. Area lights provide a more realistic lighting result than purely punctual lights.
* _**Spherical Light**_ - Light being emitted from a sphere of some radius  
* _**Disk Light**_ - Light emitted from a arbitrarily oriented 2D circle of some radius. Can emit from one side or both.  
* **_Capsule Light_** - Light emitted from a tube/cylinder with spherical end-caps. Controlled by end points plus a radius.  
* _**Quad Light**_ - Light emitted from an  arbitrarily oriented 2D rectangle of some width and height. Can emit from one side or both. Quad lights have two rendering methods - a cheap approximation, and a more expensive and accurate version using linearly transformed cosines.  

The area light sample allows you to setup a light and test it against any model and material. Multiple instances can quickly be created to test against a variety of metalness and roughness values since these impact the lighting result the most.
![image2020-12-9_14-42-10](https://user-images.githubusercontent.com/79114701/168164054-0e24a05d-8730-4ff7-a3a2-5ce7b3128fca.png)
**Sample Menu:**  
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
_**Check Depth of Field enable/disable switching**_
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
_**Aperture F**_  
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
**_Scene_**- This controls the currently displayed scene in the sample, either Cornell Box or Bistro.  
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
<br/>
Note than changes to Manual Compensation and Minimum and Maximum Exposure also affect the exposure value when Eye Adaptation is enabled.



# LightCulling  
**Description**  
Atom implements a high-performance light culling system that divides the screen into small pixel tiles and then culls lights and decals against those tiles.  
<br/>
The Baseviewer LightCulling example is a place to spawn hundreds of lights and decals of different types in order to test correctness and measure performance improvements.  
<br/>
Note that there may be some squarish flickering if a huge number (~250) of lights overlap a single tile. This is to be expected.  
<br/>
**Debug Menu**  
By default there is a large menu bar on the right hand side showing the following:  
 a. Performance metrics  
 b. Light spawn controls  
 c. Heatmap activation controls  
<br/>
**Test Cases (with expected results and screenshots)**  
![baseview](https://user-images.githubusercontent.com/79114701/170115905-300a2828-9209-49d2-83b7-5cdd8b7a1047.png)  
<br/>
![baseview HM active](https://user-images.githubusercontent.com/79114701/170115947-a65941fd-b67b-4ff3-839d-5aa63a9763a0.png)  
<br/>
**Automation**  
The lights are always spawned in the same location, which should aid testing. However the framerate counter on the right hand side may complicate matters if the UI layer is taken for comparison.  
<br/>
**Platform Support**  
This sample has been tested on D3D12 and Vulkan, on AMD and Nvidia hardware.  
<br/>





# Parallax
**Description**  
The sample demonstrates the effect of parallax mapping and pixel depth offset. By default you will see a cube embedded in rocky terrain with a directional light orbiting around it and casting a shadow.  
<br/>
**Debug Menu**  
![image2020-10-8_18-35-47](https://user-images.githubusercontent.com/79114701/170116339-28c49983-6390-428a-a621-a23c60259039.png)  
<br/>
In Lighting menu, you can select different light type to see the effect. (Only 2 light types support shadows now, we can add other light types in the future)  
<br/>
In the Parallax Setting menu, you can enable/disable parallax to see the effect, all the menu below will be hidden if parallax is disabled.  
<br/>
When PDO is enabled, the parallax shifting is also applied to the depth and shadow shaders, giving a better visual appearance with higher cost.  
<br/>
Factor can be used to adjust the level of the parallax illusion, making the terrain appear deeper or more shallow.  
<br/>
You can chose between different algorithms, the lower ones are the more time consuming algorithms, which will produce better result.  
<br/>
The different Quality levels control the number of iterations used to evaluate the surface; the more steps you have, more accurate the result and the more costly the calculation.  
<br/>
**Test Cases (with expected results and screenshots)**  
<br/>
**Automated**  
Run the script  parallaxtest.bv.luac  
<br/>
**Manual**  
https://user-images.githubusercontent.com/79114701/170117456-5bdb1ce4-4f62-4dae-a10c-2204b125a810.mp4  

As shown in the video below...  
1. First increase the Factor value so you can see the depth effect really well.
2. Observe the orbiting light.
3. Rotate the camera and observe the terrain looks good, the cube is intersecting the terrain, deeper parts of the terrain disappear as they are occluded by closer higher parts of the terrain.
https://user-images.githubusercontent.com/79114701/170117456-5bdb1ce4-4f62-4dae-a10c-2204b125a810.mp4  
4. Change to Spot Light. The results should be similar to the Directional Light but looks like a spot light of course.
5. Turn off auto-rotation. The light should stop in a fixed position.
6. Drag the Direction slider. The light short rotate according to your input.
7. Toggle Enable Parallax. You should see the effect turn off and on.
https://user-images.githubusercontent.com/79114701/170117479-99f08485-4c32-4377-ab8d-7eedd2bbc635.mp4  
8. Toggle Enable PDO. The terrain itself should still appear to have depth, but there won't be any shadows cast inside the terrain, and the cube and its shadow will look like they are floating above the terrain.
https://user-images.githubusercontent.com/79114701/170117506-23d800de-1850-4e72-9d6d-745e82c797b1.mp4  
<br/>
9. (For the next couple steps, put the camera at a low angle; this will show the quality differences more clearly).
* Cycle through each of the Algorithm options and notice the quality increase as you go down the list (the bottom 2-3 algorithms may show only a subtle difference between them).  
<br/>
* Cycle through each of the Quality levels and notice the quality increase as you go down the list.  
10. Try dragging each of the Plane Setting sliders to some non-default position and observe changes in the shape, size, and orientation of the terrain. The important thing to look for here is unnatural distortions (if it doesn't look wildly broken, it's probably working right).  
https://user-images.githubusercontent.com/79114701/170117590-dcdeb558-c0e9-47c6-abe2-ed3446fa4924.mp4  
<br/>
**Platform Support**  
Should be able to run on all platform.  
<br/>  





# Shadow
**Description**  
This example shows shadows for directional and spot lights in a simple scene.  It has more control options than the ShadowedBistro Example.  
<br/>
It contain two meshes (floor and bunny), a directional light with shadows, and three spot lights with shadows.  
<br/>
**Debug Menu**  
You can move camera by mouse.  
<br/>
You can check the shadows with default setting, but this example has the following control options.  
![Shadow_Menu](https://user-images.githubusercontent.com/79114701/170118518-797806e3-7300-471c-8ab4-0fad73902ac1.png)  
**Test Cases (with expected results and screenshots)**  
By mouse dragging with pressing middle or right button, or scrolling mouse wheel, you can move camera.  The following screenshots are of the initial camera position.  You can also stop the move of light by removing checks in "Auto Rotation" checkboxes in Directional Light and Spot Lights section.  
<br/>
The default setting with Directional Light → Direction is 0 deg and Spot Lights → Base Direction is 0 deg.  We refer this setting by (0).  
<br/>
![Shadow_dir0_spot0](https://user-images.githubusercontent.com/79114701/170118964-22cb5665-6341-4c4a-aecd-d01e1b62445b.png)  
From (0), setting Intensity to 0 of each Red/Green/Blue in Spot Lights section, you can see shadows of only directional light.  We refer this setting by (0-D).  
<br/>
![Shadow_only_directional](https://user-images.githubusercontent.com/79114701/170119062-e7112a9d-119d-47cb-88d5-4b88eec9c35e.png)  
<br/>
From (0), setting Intensity to 0 of Directional Light, you can see shadows of only spot lights. We refer this setting by (0-S).
![Shadow_only_spot](https://user-images.githubusercontent.com/79114701/170119178-1a0e9bd3-ef34-44f1-a3b0-ae62874ceb16.png)  
<br/>
From (0-D), setting enabling "Debug Coloring" in Directional Light section, you can see how cascade is split.  
![Shadow_debug_color](https://user-images.githubusercontent.com/79114701/170119232-10735ccb-7883-4320-b8d6-5d346009babe.png)  
<br/>
From (0-D), setting FoVY to 20 deg in Camera section, you can see the shadows in a zoomed-in view.  We refer this setting by (0-D-Z)  
![Shadow_zoomed](https://user-images.githubusercontent.com/79114701/170119522-4d317e69-e1e8-4dd2-9e66-3128637a0780.png)  
<br/>
From (0-D-Z), setting Filtering to "ESM+PCF" and "Boundary Width in meter" to 0.1 in Directional Light section, you can see shadow boundary is soften. (This feature is disabled in MVP 0.5.)  
![Shadow_ESMPCF](https://user-images.githubusercontent.com/79114701/170119592-bd117867-bef9-4820-8924-04f984e58f7f.png)  
<br/>
From (0-S), disabling "Enable Shadow" checkboxes for Green and Blue in Spot Lights section, you can see only Red light has shadows.  
![Shadow_only_red_has_shadow](https://user-images.githubusercontent.com/79114701/170119683-e3812576-2218-4454-95a5-c6eb0479878d.png)  
<br/>
From (0-S), setting "Intensity" to 0 for Green and Blue in Spot Lights section, you can see only Red light appears with shadows.  
![Shadow_red_only](https://user-images.githubusercontent.com/79114701/170119794-2e2fa247-a8db-47ad-b60f-4314aab9b6c0.png)  
<br/>
**Platform Support**  
It was checked with DX12 and Vulkan on Windows OS PC.  
<br/>
It was not checked the other platform yet like macOS, iOS, or Android.  
<br/>



# ShadowedBistro
**Description**  
This example shows shadows for directional and spot lights in a relatively complex scene.  It may contains more meshes and more spot lights, and lesser control options than Shadow Example.  For the test for more detailed control of lights and shadows, use of Shadow Example is recommended.  
<br/>
It contain only a mesh, BistroExterior, a directional light with shadows, and variable count of spot lights with shadows.  
<br/>  
**Debug Menu**  
You can move camera by ASDWQE key and mouse.  
You can check the shadows with default setting, but this example has the following control options.  
![ShadowedBistro_Menu](https://user-images.githubusercontent.com/79114701/170133965-27b69867-25ee-4c15-9018-84c9c487069c.png)  
<br/>
**Test Cases (with expected results and screenshots)**  
By pressing ASDWQE keys and mouse, you can move camera to a location where you can see shadows of directional and spot lights.  The following screenshots are of initial camera location.
<br/>
The default setting.
<br/>
![ShadowedBistro_Default](https://user-images.githubusercontent.com/79114701/170134151-5930ad7f-101d-4cdc-8037-db0bb795a5ef.png)
<br/>
By setting Directional Light's Intensity to 0, you can see lights and shadows of only spot lights.  
![ShadowedBistro_spotlightshadows](https://user-images.githubusercontent.com/79114701/170134209-0f2c2f64-87a3-40ab-b913-9f61a10865b2.png)  
By setting Spot Light's Intensity to 0, you can see lights and shadows of only directional lights.  
![ShadowedBistro_directionallightshadows](https://user-images.githubusercontent.com/79114701/170134279-b425555e-5d53-4b35-9a44-20a13ae71125.png)  
<br/>
By removing check of Spot Light's "Enable Shadow", you can see spot light without shadows.  (We do not have the corresponding checkbox for directional lights.)  
![ShadowedBistro_wo_spotlightshadows](https://user-images.githubusercontent.com/79114701/170134340-25a3a59d-b4b5-4deb-ba44-6d260f7c53c5.png)  
<br/>
By changing Spot Light's Number, you can increase/decrease the number of spot lights.  (The maximum number depend on the device.  If the device does not have sufficient memory, it may crash. The screenshot below is of number 50.)  
![ShadowedBistro_50spotlights](https://user-images.githubusercontent.com/79114701/170134409-7df70307-1a25-4a75-a79a-59490305cf85.png)  
<br/>
**Platform Support**  
It was checked with DX12 and Vulkan on Windows OS PC.  
It was not checked the other platform yet like macOS, iOS, or Android.  
<br/>


# SSAO
**Description**  
The SSAO (Screen Space Ambient Occlusion) sample loads Bistro and outputs the computed SSAO values to the screen:  
<img width="887" alt="SSAO Pic 01" src="https://user-images.githubusercontent.com/79114701/170134762-2782d75f-7735-46ba-af1c-247293a6bb82.png">  
<br/>
**Debug Menu**  
The SSAO sample lists the following options in it's ImGui menu:  
<br/>
* SSAO Strength: The strength of the SSAO effect - the higher this value the darker the SSAO will appear  
* Enable Blur: Whether a blur is applied to the computed SSAO buffer. Enabling with result in a smoother looking SSAO image  
* Blur Strength: How strong of a blur to apply to the SSAO. Weaker values will result in a sharper albeit more noisy image.  
* Blur Sharpness: The SSAO blur tries to respect geometric edges to avoid smearing the SSAO across edges or objects. Increasing this value will result in a sharper looking blur, whereas decreasing it will result in a softer looking SSAO blur.  
* Blur Edge Threshold: An edge threshold can be specified for the blur to ignore depth changes of a certain value. This has the most effect at small values.  
* Enable Downsample: Whether to downsample the depth buffer and perform SSAO and blur on the downsampled result before upsampling. This is an optimization that results in less detailed SSAO.  
<br/>
**Test Cases**  
The sample should load the Bistro level and display SSAO similar to the image above. Each of the above listed parameters when modified should have the described effect.  
<br/>
Automation: There is no automated screenshot for SSAO yet but one will be added in the near future.  
<br/>



# SSR
**Description**  
The SSR example demonstrates Screenspace Reflections.  It consists of a simple scene with three models and a ground plane, with the ability to adjust the material on the ground plane.  
<br/>
![SSR Sample](https://user-images.githubusercontent.com/79114701/170135176-0e80cb38-3750-470e-ac43-ebb3b1c919a1.png)  
<br/>
The debug panel provides the following options:  
![SSR Sample Sidebar](https://user-images.githubusercontent.com/79114701/170135283-72f71c5d-3653-405c-9608-5a70784c7f39.png)  
<br/>
* Enable SSR.  Enables or Disables the rendering of screenspace reflections in the scene.  
* Ground Plane Material.  Selects the type of material used on the ground plane.  Each option provides a material with a different roughness value.  
<br/>

# Tonemapping
**Description**  
This sample helps visualize how our ACES tone mapping will affect various colors and levels of brightness.  The test pattern texture contains a wide range of colors which can be interpreted as sRGB, linear sRGB, ACEScg, or ACES2065. These colors are then put through our tone mapping pipeline and displayed on the screen.  
<br/>
**Test Pattern**  
The test pattern is a 32 bit per channel texture allowing the full range of floating point values to be represented. The top section contains Ev100 values, and the bottom contains linear values. Each of those sections is split into 7 rows for various colors.  
<br/>
_**Top Row - EV100**_  
![image2021-2-25_12-55-50](https://user-images.githubusercontent.com/79114701/170146645-db5ee4a2-d3cd-42de-8f3f-806ad7c01e70.png)  
<br/>
The top row contains values related to EV100 stops, where EV of 0 represents medium gray, or 0.18 raw. The numbers at the top are the EV100 values, while the numbers on the bottom are the raw brightness values encoded in the texture.  
<br/>
_**Bottom Row - Linear**_  
![image2021-2-25_13-0-55](https://user-images.githubusercontent.com/79114701/170146727-36a2b5b8-79a2-4edd-a0f8-47c3fa512a9f.png)  
<br/>
**Input Color Space**  
The test pattern texture can be interpreted as being in several different color spaces. That color space is then converted to our working space (ACEScg) before going through the rest of the tonemapping pipeline.  
<br/>
sRGB color spaces - https://en.wikipedia.org/wiki/SRGB  
<br/>
* sRGB - This is a perceptual space that many people are used to working with roughly corresponding to a gamma of 2.2. 1.0 represents white, and 0.5 represents medium gray.  
* Linear sRGB - Uses the same color primaries as sRGB, but without the gamma curve.  
<br/>
ACES color spaces - https://en.wikipedia.org/wiki/Academy_Color_Encoding_System  
<br/>
* ACEScg - This is our working space, so no actual color transformation takes place in this mode - the color values from the texture are interpreted as-is. ACEScg is the recommended working space for use with rendering.  
* ACES2065 - This is the "standard" ACES color space using the AP0 primaries and recommended for long term storage of image data.
<br/>  

# Transparency  
**Description**  
The sample test for transparency material.  
10 double sided quads are put in the scene, apply default transparency material with different color.  
<br/>
**Test Cases (with expected results and screenshots)**  
A lua script is written to test the sample, take 2 screenshots from front and back of the quads queue.  
![image2020-10-8_13-54-46](https://user-images.githubusercontent.com/79114701/170155353-9636c224-3ecb-4327-b476-630e329b49a6.png)  
<br/>
**Platform Support**  
Should be able to run on all platform.  
<br/>

