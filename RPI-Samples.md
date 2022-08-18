# AssetLoadTest
**Description**  
The AssetLoadTest sample can be accessed by using BaseViewer's Samples → RPI/AssetLoadTest menu.  
<br/>
This sample demonstrates Atom's ability to quickly load meshes and render many objects at high frame rates. It renders a grid made up of selected models and materials. The models and materials can be set to reload at a regular cadence. It is also possible to see the effects of pushing new transforms to each draw every frame.  
<br/>
![image2020-6-17_13-43-2](https://user-images.githubusercontent.com/79114701/170765589-339b2d64-f1f9-4926-9449-a864d78a5a97.png)  
<br/>
**Debug Menu**  
<br/>
_**Switch (Materials / Models) Every N Seconds**_  
When checked, the (materials / models) on all of the objects will be randomly reassigned based on the (materials / models) white list.  
<br/>
_**Update Transforms Every Frame**_  
When checked, this pushes a new transform to each draw individually each frame. This is useful to test the performance of large numbers of moving objects.  
<br/>
_**Lattice Width / Height / Depth**_  
Controls the number of objects to render. Maximum objects for this test is 20x20x20 = 8000.  
<br/>
_**Materials**_  
Shows a list of available materials. Materials can be added or removed from the white list. Only whitelisted materials will be applied to objects in the scene.  
<br/>
_**Models**_  
Shows a list of available models. Models can be added or removed from the white list. Only whitelisted models will appear in the scene.  
<br/>
<br/>
**Test Cases (with expected results and screenshots)**  
<br/>
_**Test Case 1 - Basic Functionality**_  
1 Run the RPI/AssetLoadTest sample. There should be no errors, warnings, or asserts.  
2 If the model or material white lists are empty, add one material and model to each (the defaultPBR material and cube model work well).  
3 Make sure the whitelisted model displays with the whitelisted material.  
<br/>
![image2020-6-17_14-16-32](https://user-images.githubusercontent.com/79114701/170766127-d9e314dd-aa5b-40c0-a5c8-5e4c26faeb64.png)  
<br/>
_**Test Case 2 - Model and Material Reloading**_  
1 Add some additional models and materials to the white list.  
2 Make sure both switch models / materials every second is selected.  
3 The models and materials should reload and shuffle positions every n seconds.  
<br/>
![image2020-6-17_14-19-51](https://user-images.githubusercontent.com/79114701/170766229-341ce201-02cf-4213-8c11-c0fd10dfb26e.png)  
<br/>
_**Test Case 3 - Displaying Many Models**_  
1 Turn off model and material reloading.  
2 Remove any models from the model list with large polygon counts -  
>a. Cube, Suzanne, or Sphere work well, Bunny does not since it's polygon count is high  
>b. The point with this test is to stress out the CPU side of the renderer. If the models are too complicated, then the bottleneck will be the GPU.  

3 Increase the width / height and depth to 20. It may take several seconds to create all the draw packets when clicking the last slider to 20.   
4 Once all of the draws have been created, it should render at a reasonable framerate. Check View→Framerate Histogram to see current framerate.  
5 Turn on "Update Transforms Every Frame". This should cause all of the objects to start rotating, along with a small drop in framerate.  
<br/>
![image2020-6-17_14-35-4](https://user-images.githubusercontent.com/79114701/170776738-4c5256ab-c093-4e95-b5b7-668540097000.png)  
<br/>
**Automation**  
Currently not available.  
<br/>
This sample works well as a performance test, so we should add automation support to allow
* Setting the materials / meshes in the white list.
* Controlling the width / height / depth of the lattice.
* Allow reloading of the materials or meshes on demand.

**Platform Support**  
This sample should work on all supported platforms.
<br/>


# AuxGeom
**Description**  
This example aims to use all types of AuxGeom Draw.  
<br/>
**Debug Menu**  
No debug menu for this example, just Mouse & Keyboard control the camera.  
<br/>
_**Test Cases (with expected results and screenshots)**_  
This is the whole level, it will require camera navigation to check each of the cases  
![WholeLevel](https://user-images.githubusercontent.com/79114701/170780130-4bcbd253-e88a-4f2f-afe5-d1c3ca6a3584.png)
<br/>
<br/>
The cases can be broken down into several groups:  
**_Shape Draws_**  
![ShapesTestAll](https://user-images.githubusercontent.com/79114701/170780273-05c0cdd1-cd16-406c-b3d3-f0c17fea8103.png)  
<br/>
**Box Draws**
![BoxesTestAll](https://user-images.githubusercontent.com/79114701/170780329-034ac858-4317-4084-aa85-7bda996c0e9e.png)  
<br/>
_**Triangle Draws**_  
![120KTriangleDraws](https://user-images.githubusercontent.com/79114701/170780432-dd0aa387-6621-4ab3-bfe7-b845fc7b3efb.png)  
![SingleTrianglesTransparentAndOpaque](https://user-images.githubusercontent.com/79114701/170780451-19a77b30-677b-4bd1-b833-09fd9080b7be.png)  
![4CubesOfTriangles](https://user-images.githubusercontent.com/79114701/170780460-a9a22676-83be-418e-a82b-ba4959a3fd74.png)  
<br/>
_**Line Draws**_  
![DrawLines](https://user-images.githubusercontent.com/79114701/170780548-fdeb0930-9a19-457a-b705-4b9011b1b4df.png)  
<br/>
_**Point Draws**_  
![PointDrawTest2](https://user-images.githubusercontent.com/79114701/170780639-fb21ea52-52cf-4c6c-8a7e-5f3e8415c86d.png)  
<br/>
_**Depth Control Tests**_  
![DepthTestWriteAbove](https://user-images.githubusercontent.com/79114701/170780740-d5dd606f-14ad-45c6-a77a-7d1401dcc1b2.png)  
![DepthTestWrite1](https://user-images.githubusercontent.com/79114701/170780751-1c6d8dfa-85c4-4159-8520-2b90a85df096.png)  
![DepthTestWrite2](https://user-images.githubusercontent.com/79114701/170780776-4d00f9ac-41e6-49d9-b190-547236bf4a9d.png)  
<br/>
<br/>
**Shape Draws**  
This test draws a 3d grid of shapes.  
_**3 Layers of Shapes**_  
Top: Cylinders  
Middle: Cones  
Bottom:Spheres  
![YellowShapesTest](https://user-images.githubusercontent.com/79114701/170781027-a6eea45a-a752-4b6a-8d32-ff4ff6151687.png)  
<br/>
_**Each Shape in 3 vertical layers**_  
Middle: DepthTest On & DepthWrite Off, DepthTest Off & DepthWrite On  
Bottom: Opaque & Translucent  
![YellowShadedSpheres](https://user-images.githubusercontent.com/79114701/170781982-6c4c78f7-2aad-48cd-9fde-a4dc9437e1f8.png)  
<br/>
If you line up the middle rows you can see them overwrite each other like this  
![SpheresWithDepthTestWriteToggled](https://user-images.githubusercontent.com/79114701/170782025-bbb6c515-eaf1-46a0-8799-a0315f81640f.png)  
<br/>
_**Each Shape with 3 styles**_  
Wireframe, Solid, Shaded  
![YellowSpheresAll](https://user-images.githubusercontent.com/79114701/170782163-da099ce9-c97a-4e90-be67-133bcb4f9086.png)  
<br/>
_**Each Shape in 4 different sizes & orientations**_  
![SpheresOfDifferentSizes](https://user-images.githubusercontent.com/79114701/170782331-0ad8b8fd-8a3f-451d-9746-a3265121c24c.png)  
![4ConesSizesOrientations](https://user-images.githubusercontent.com/79114701/170782342-966308ee-cbe8-4847-a6dc-2e6a197bc12b.png)  
![4ShadedCylindersSizesOrientations](https://user-images.githubusercontent.com/79114701/170782354-462a2582-ee84-48fc-8e8c-185722856046.png)  
<br/>
_**Box Draws**_  
This test draws a 3D grid of boxes  
OBB = Oriented Bounding Box  
AABB = Axis Aligned Bounding Box  
<br/>
_**5 Rows**_  
Top: local space AABB converted to OBB and placed with a transform  
2nd: world space rotation OBB , offset by draw transforms  
3rd: world space OBB  
4th: transformed AABB  
5th: plain world space AABB.  
![Boxes5Rows](https://user-images.githubusercontent.com/79114701/170782722-f5d01c00-8336-49ed-a41b-d33a701138ab.png)  
<br/>
_**3 Columns**_  
Wireframe, Solid, Shaded.  
![Boxes5Rows3Columns](https://user-images.githubusercontent.com/79114701/170782793-ced88717-a3cf-4c6c-9328-663a53b91343.png)  
<br/>
_**4 different sizes and orientations**_  
![4SizesOrientations](https://user-images.githubusercontent.com/79114701/170782871-84476d7a-df04-43aa-b4f9-2782779d2a49.png)  
<br/>
<br/>
**Triangle Draws**  
This tests the various ways of submitting raw triangles to AuxGeom  
<br/>
_**Mass submit single triangles**_  
![120KTriangleDraws](https://user-images.githubusercontent.com/79114701/170783005-336bed6d-acc9-46c1-8679-ebea8acbe45c.png)  
This test submits 120K DrawTriangle calls to build up the plane.  
<br/>
_**Single Colored Opaque and Translucent Triangles**_  
![SingleTrianglesTransparentAndOpaque](https://user-images.githubusercontent.com/79114701/170783128-1a7459f2-3ea6-4531-8e0f-ba3fe26c1af2.png)  
This test draws 2 rows of intermingled opaque and translucent triangles. One row is 8 calls to DrawTriangle and the other is made of 2 calls to DrawTriangles. Both rows should look the same and the translucent triangles shouldn't incorrectly draw over another triangle  
<br/>
_**Cubes of Triangles**_  
![4CubesOfTriangles](https://user-images.githubusercontent.com/79114701/170783254-5cf3fdf1-2fe1-4dc6-b57d-9951e47f0592.png)  
This test draws 4 boxes using triangles. 2 Boxes are multicolored to test color interpolation. 2 Boxes are single color. One box of each color type is translucent.  
<br/>
**Line Draws**  
<br/>
_**Crosses**_  
![DrawLinesCrosses](https://user-images.githubusercontent.com/79114701/170784396-9cd8110f-ba3b-405a-9be3-bc8632ed66f1.png)  
This test draws 2x2 3d crosses, one row is transparent, the other is opaque. One column is Black, the other is multi colored.  
<br/>
**Pyramids**  
![DrawLinesPyramids](https://user-images.githubusercontent.com/79114701/170784527-5f79fe66-d657-4c46-b5ca-cee8b122d380.png)  
This test draws 2x2 3d pyramids. One row is transparent, the other is opaque. One column is Black, the other is multi colored.  
<br/>
_**Single Colored Poly Lines**_  
![SingleColorPolyLine](https://user-images.githubusercontent.com/79114701/170784602-bd2b58aa-b041-457e-ba3c-a5bb29b01f3e.png)  
This test draws 2x2 single color polylines. One row is transparent, the other is opaque. One column is open, the other is closed.  
<br/>
<br/>
_**Point Draws**_  
This draws 3 intersecting planes of points.  
![PointDrawTest2](https://user-images.githubusercontent.com/79114701/170784698-7f34b9d4-55ab-4ec0-8188-88a5772aafd3.png)  
The red points are drawn by individual calls to DrawPoint. The green points are drawn with a single call to DrawPoints. The blue points are drawn with a single call to DrawPoints, each point has a different translucency value.  
<br/>
_**Depth Test**_  
This test draws a series of cubes with depth testing and depth writes toggled to validate we see the expected result. The left side is drawn using AABB's and the right is drawn using triangles. Both sides should produce the same result. The red cube should draw over the green cube. The blue cube should draw over all the other cubes. The yellow cube should draw over the green cube but behind the red and blue cubes.  
![DepthTestWrite1](https://user-images.githubusercontent.com/79114701/170784864-956e45db-595a-4e84-a20a-c3c8caee55d9.png)  
![DepthTestWrite2](https://user-images.githubusercontent.com/79114701/170784867-a6212ac4-8ec8-4672-8670-78f8ec610d95.png)  
<br/>
**Platform Support**
It was checked on Windows with DX12 and Vulkan.  
Unverified on Mac, iOS, Android, & Linux.  
<br/>



# BistroBenchmark
**Description**  
The BistroBenchmark sample can be accessed by using BaseViewer's Samples → RPI/BistroBenchmark menu.  
<br/>
The long term goal for this sample is to show many different features of Atom, and allow profiling of all of these systems working together. Currently it is rather simple, and just uses the Bistro model, a directional light, physical sky, and one global image base light.  
![image2020-6-18_14-42-40](https://user-images.githubusercontent.com/79114701/170785036-dd655cef-bfc0-4644-8995-06d9dddf7a23.png)  
<br/>
The sample loads automatically, and plays 10,000 frames over a fixed path. To allow for easy screenshot comparison, specific frame numbers always exist in the same location no matter the frame rate. Higher frame rates simply lead to the test being completed more quickly.  
<br/>
**Test Cases**  
The Bistro sample is made to run completely automatically, and is ideally used with automation. To test manually:  
1 Open the Bistro Sample.  
2 Let it run to completion.  
There should be no errors or crashes over the course of the run  
<br/>
**Metrics**  
After the camera fly-through is complete, a screen is presented that gives the performance metrics for that run. An XML file named bistroRun_#.xml is also stored to Cache\BaseViewer\pc\user\benchmarks\ with the statistics, where # is an integer timestamp.  
![image2020-6-18_16-9-54](https://user-images.githubusercontent.com/79114701/170785698-1d8c8a59-f2fb-499c-b3bf-c7313f4d1d5f.png)  
<br/>
**Automation**  
Specific frames can be captured in the bistro benchmark using the "-screenshot" command line option followed by a comma separated list of which frame numbers to capture. The list should not include spaces, so something like "-screenshot 100,101,102". The Bistro benchmark always runs for a specific number of frames, so it should be possible to compare two frames with the same number. The file name follows the format "screenshot_bistro_n.dds" where n is the frame number. -screenshotFolder can also be used to set the location that these screenshots are saved to.  
<br/>
**Platform Support**  
The bistro sample should run on all platforms.  
<br/>
<br/>



# Decal
**Description**  
This sample is a testbed for the Atom Decal system. It projects a large number of decals onto various objects with different materials and settings.  
<br/>
**Screenshots**  
![updated cal](https://user-images.githubusercontent.com/79114701/170791924-d3e207c3-5ae2-4192-9b7a-df5b968beaab.jpg)  
<br/>
**Automation**  
This sample can be run directly with command line -sample RPI/Decals. Decals.bv.lua is the file that controls the BaseViewer automation testing.  
<br/>
**Platform Support**  
Decals are a core feature and should run on all platforms that Atom can run on  
<br/>
<br/>


# DynamicDraw
**Description**  
This sample demonstrates how to create and initialize DynamicDrawContext and render several triangular pyramids with different render states by using the DynamicDrawContext.  

The primitives rendered in this samples show render state change which include: face cull modes, primitive types, depth states and blend states. It also include drawing with different viewport.  
<br/>
**Debug Menu**  
The DynamicDraw sample can be accessed by using BaseViewer's Samples→RPI/DynamicDraw menu.  
<br/>
On the example's sidebar menu there are several check boxes which are using to show/hide the draw call for certain render states.  
<br/>
_**CullMode::None.**_ Renders a triangular pyramid without face culling when it's checked.  
<br/>
_**CullMode::Front.**_ Renders a triangular pyramid with front face culling when it's checked.  
<br/>
_**CullMode::Back.**_ Renders a triangular pyramid with back face culling when it's checked.  
<br/>
_**PrimitiveTopology::LineList.**_ Renders a triangular pyramid using line lists when it's checked.  
<br/>
_**Alpha Blend.**_ Renders a triangular pyramid with alpha blend enabled when it's checked.  
<br/>
_**Alpha Additive.**_ Renders a triangular pyramid with alpha blend enabled when it's checked. The blend mode is additive.  
<br/>
_**Per Draw Viewport.**_ Renders a triangular pyramid in a viewport over top left corner of the window when it's checked.  
<br/>
<br/>
**Screenshots**
![image2020-12-7_15-50-45](https://user-images.githubusercontent.com/79114701/170792158-737635dc-1858-4b7e-a84b-5e97fabe8a03.png)  
<br/>
**Automation**  
The automation test for this sample is BaseViewer/Scripts/DynamicDraw.bv.lua.  
<br/>
**Platform Support**  
The sample should work on all platforms  
<br/>
**Screenshots**  
![image2020-12-7_15-50-45](https://user-images.githubusercontent.com/79114701/170792539-55dd652b-4700-4178-b1bb-12056fb55d0f.png)  
<br/>  
**Automation**  
The automation test for this sample is BaseViewer/Scripts/DynamicDraw.bv.lua.  
<br/>
**Platform Support**  
The sample should work on all platforms.  
<br/>
<br/>



# DynamicMaterialTest
**Description**  
This sample demonstrates that we can make multiple independent instances of a material, and update those material instances' properties in real time. These features are an important foundation for supporting gameplay scripts that update the appearance of objects.  
<br/>
All of the objects in this scene are using the same material asset, but they each have a unique instance of that material. (The objects could all share the same material instance, which is better for performance, but then their appearances could not change independently). There are a few different materials available for use. In each case, the material continually oscillates its appearance.  
<br/>
There is a small performance panel that shows how long it takes to update all the materials, and the average time per material.  
<br/>
![DynamicMaterials1small](https://user-images.githubusercontent.com/79114701/170793340-18b64483-5ef3-4f58-8ed3-38b73c65c09a.gif)  
<br/>
![DynamicMaterials2small](https://user-images.githubusercontent.com/79114701/170793386-4d80ca0b-a638-47af-b7fc-5fe26f755f3f.gif)  
<br/>
**Debug Menu**  
The first three options control the size of the lattice, to add or remove objects. The "Enable Dynamic Updates" checkbox can be used to pause the color cycle. There is also a readout of the number of objects in the lattice.  
<br/>
**Test Cases (with expected results and screenshots)**  
<br/>
_**Test Case 1 - Basic Functionality**_  
1 Run the RPI/DynamicMaterialTest sample. There should be no errors, warnings, or asserts.  
2 Navigate around to get a good view of the lattice of objects. The colors should all be oscillating as shown in the gifs above.  
3 Toggle the "Pause" setting. This should pause the color cycle.  
4 Toggle the "Pause" setting again. This should continue the color cycle.  
5 Adjust the Lattice Width, Height, and Depth. Notice the number of objects on screen change accordingly.  
6 Switch between the various Materials that are available. Notice the different appearance and performance characteristics.  
<br/>
_**Test Case 2 - Stress Test**_  
1 Run the RPI/DynamicMaterialTest sample. There should be no errors, warnings, or asserts.  
2 Navigate around to get a good view of the lattice of objects. The colors should all be oscillating as shown in the gifs above.  
3 Gradually increase Lattice Width, Lattice Height, and/or Lattice Depth to push the system to its limits.  
4 Watch for errors including:  
> a. Errors, Warnings, or Asserts reported.  
> b. No crashes.  
> c. All objects continue to show the oscillating color behavior (see screenshot below for example failure case; notice the white objects).

_**Note:**_ I have been able to get all the way up to 20x20x20 without issues; I'm not sure whether that's possible on all hardware. The framerate was terrible though :)
<br/>
![image2020-12-16_14-4-26](https://user-images.githubusercontent.com/79114701/170793742-31160aef-bf6e-4eff-a031-9452e085b025.png)  
<br/>
![image2020-12-16_14-8-54](https://user-images.githubusercontent.com/79114701/170793760-68b13754-1d4c-41ce-ab80-8e45aa20a517.png)  
<br/>
**Metrics**  
Check the "Total Material Compile Time" metric shown at the bottom right. Expected relative performance should be something like below for 100 objects (5x5x4 lattice). Note this will vary depending on the performance capabilities of your computer, but the relative ratio between the different materials should be similar to the ratios shown here.  
<br/>
![Dynamic_material_chart](https://user-images.githubusercontent.com/79114701/170794063-0aac36db-b4ae-4573-9bd3-dda2722b867f.png)  
<br/>
**Automation**  
None at this time.  
<br/>
**Platform Support**  
This should work on all platforms.  
<br/>
<br/>




# MaterialHotReloadTest
**Description**  
This sample makes changes to source data files to test the hot-reload of material and shader assets. It works by copying data from txt files in BaseViewer\Materials\HotReloadTest\TestData, using them to create Atom source data files like .materialtype, .material, .shader, and .azsl files. A set of buttons provide a convenient way to trigger these data file changes. Just click one, wait for a few seconds, the Asset Processor will bake the updated data files, and you'll see the viewport refresh to show the latest material.  
<br/>
The readout at the bottom of the screen provides some information about which shader variant is being used, for example "Root" or "Fully Baked".  
<br/>
![image2020-12-7_16-58-36](https://user-images.githubusercontent.com/79114701/170794120-ff2052f5-5a20-4079-9a28-e14496a91b7a.png)  
<br/>
![image2020-12-7_16-53-11](https://user-images.githubusercontent.com/79114701/170794139-c24ea591-428d-4321-8486-20ed9c8df6af.png)  
<br/>
**Debug Menu**  
The menu consists of a set of buttons for updating source data files. Clicking each button will update a data file in the BaseViewer\Materials\HotReloadTest\Temp folder with new content. This will cause the AP to reprocess the asset and reload it in the runtime.  
<br/>
The buttons for HotReloadTest.material, .materialtype, .shader, and .azsl all affect the striped square in the middle. The change caused by each button should be pretty self-explanatory. For example, "Wavy Lines" will update HotReloadTest.materialtype to make the pattern have wavy lines instead of straight lines.  
<br/>
The HotReloadTest.shadervariantlist buttons will affect which shader variant is used to render the square in the middle. This won't have any visual impact on the square itself, but the rectangle underneath will show which variant is being used. Clicking the "None" button should result in always using the "Root" variant. Clicking "All" should result in always using the "Full Baked" variant. Clicking "Only Wavy Lines" or "Only Straight Lines" will use either the "Fully Baked" variant or the "Root" variant depending on whether the material is rendering straight lines or wavy lines.  
<br/>
Each source data file has an indicator that shows what the status of the asset in the Asset Processor: Missing, Queued, Compiling, Compiled, or Failed.  
<br/>
<br/>
**Test Cases**  
Automated: Run the script [materialhotreloadtest.bv](http://materialhotreloadtest.bv/).luac  
Manual: Click each button, wait until processing finishes, and you should see the viewport updated accordingly.  
Expected screenshots are shown below.  
<br/>
![image2020-12-7_21-3-1](https://user-images.githubusercontent.com/79114701/170794277-60d46f28-d0a5-49fa-88a4-3b74110abdd5.png)
<br/>



# Mesh
**Description**  
The Mesh sample can be accessed by using BaseViewer's Samples → RPI/Mesh menu.  
<br/>
It's a simple sample that displays a single mesh which can optionally have its material overridden with one of your choosing. Various meshes and models can be pinned for quick access later. The skybox is a fixed representation of sunset, and it uses a fixed global image based light for lighting.  
<br/>
![image2020-6-15_15-10-52](https://user-images.githubusercontent.com/79114701/170795204-6a52099d-0b06-4045-824b-57b2a0246fc5.png)  
<br/>
**Debug Menu**  
_**Enable Material Override:**_ Override the material(s) set on the model with a single material from the list.  

_**Materials:**_ Select a material on the list to override the default material on the model. Materials can be added and removed from the Pinned list by clicking "Pin" or "Unpun". The Pinned list provides easy access to a few materials instead of having to scroll through the whole list.  

_**Mesh:**_ Select a mesh on the list to choose which mesh displays.  Meshes can be added and removed from the Pinned list by clicking "Pin" or "Unpun". The Pinned list provides easy access to a few meshes instead of having to scroll through the whole list.  

_**Camera Controller:**_ Select which camera controller to use. ArcBall allows spinning around the model (Right-click drag to orbit. Mouse wheel to zoom. Middle-click to pan). NoClip is similar to a first person camera (WASD to move. Hold Shift to move faster. Right-click drag to turn).  
<br/>
![image2020-6-15_15-12-14](https://user-images.githubusercontent.com/79114701/170795308-16e33849-b766-4a4e-b510-292100a327be.png)  
<br/>
**Test Cases**  
_**Test Case 1: Start sample**_
Start the Mesh sample and there shouldn't be any errors or warnings. The screen shouldn't show any meshes, only an empty background (not necessarily the same one shown here).  
![image2020-6-15_15-19-20](https://user-images.githubusercontent.com/79114701/170795345-29f74dda-3f2b-48bb-a36b-f76e5b31cc5c.png)  
<br/>
_**Test Case 2: Select Meshs**_  
Ensure "Enable Material Override" is turned off. Select several different meshes from the list. Each should display with its default materials.  

Selecting bistro_research_exterior.azmodel should look like this (after navigating around using the NoClip Camera Controller):  
![BaseViewer_jnv0GEirEI](https://user-images.githubusercontent.com/79114701/170795381-3c32e002-ffa3-4a4a-946b-e216744b45d9.jpg)  
<br/>
Select testdata/objects/cube/cube.azmodel and make sure it looks like this (colored squares with numbers, and a faint bevel shape around some of the squares)  
![BaseViewer_ZFKbpUBrSl](https://user-images.githubusercontent.com/79114701/170795448-ba37c397-de25-4cb5-8d1f-30e82014ffb7.png)  
<br/>
Other examples:
![image2020-6-15_15-23-40](https://user-images.githubusercontent.com/79114701/170795480-54feb232-fbd9-49dd-8139-39c8bc78d35a.png)  
![BaseViewer_NxFotcApyP](https://user-images.githubusercontent.com/79114701/170795488-95ae054a-a1c2-44de-9230-4d91e85f4e1e.png)  
<br/>
_**Test Case 3: Override Materials**_  
Turn "Enable Material Override" on, and try several different materials to make sure they override the default material on the mesh.  
![image2020-6-15_15-28-39](https://user-images.githubusercontent.com/79114701/170795524-dc745d6b-1217-4ea3-a464-df6cadff8b1b.png)  
![image2020-6-15_15-31-58](https://user-images.githubusercontent.com/79114701/170795526-cb593964-3664-4a38-a588-652a4156365e.png)  
<br/>
_**Test Case 4: Material Details**_  
Turn "Enable Material Override" on, try several different materials, and click the "Material Details..." button (at the very bottom). This should open a dialog that shows a table of which shaders are involved, what shader options were used to request a variant, and the list of baked shader options in the supplied variant.  

(No screenshot provided at this time because the test case is failing).  
<br/>
**Automation**  
N/A - We may add automation in the future to select a specific mesh and material combination.  
<br/>
**Platform Support**  
This sample should work on all platforms  
<br/>
<br/>




# MSAA
**Description**  
This sample loads a new pipeline with MSAA enabled and a very simple scene. It is intended to make sure that the MSAA path executes without error.  
The user can select different MSAA levels and also different objects to render via the UI menu:  
![image2020-11-17_11-31-54](https://user-images.githubusercontent.com/79114701/170795677-1550fe04-0a80-4c85-a470-b2ce0e3da2d5.png)  
<br/>
**Test Cases (with expected results and screenshots)**  
As the MSAA number increases, he edges of the rendered object should be increasingly smoother and noticeably demonstrate less stair-stepping.  
<br/>
MSAA disabled:  
![msaa disabled](https://user-images.githubusercontent.com/79114701/170795739-4ac1f2b7-4d2d-454b-9215-7bade0459b01.jpg)  
<br/>
MSAA 2x:  
![msaa2x](https://user-images.githubusercontent.com/79114701/170795766-5c6b2059-d446-4049-a63e-3e2bca69e694.jpg)  
<br/>
MSAA 8x:  
![msaa8x](https://user-images.githubusercontent.com/79114701/170795808-c598b9e1-8a97-4b89-ad44-c2223dccb0e4.jpg)  
<br/>  
**Metrics**  
Performance metrics should not be necessary as this sample is intended to test correctness.  
<br/>
Automation  
[MSAA_RPI_Test.bv](http://msaa_rpi_test.bv/).lua  
<br/>
Platform Support  
Tested Vulkan and D3D12 on AMD and Nvidia hardware  
<br/>
<br/>



# MultiRenderPipeline
**Description**
This sample creates two RPI render pipelines (with same template) for one RPI scene with some features enabled for the scene. It's used to verify features could work properly with more than one render pipeline.  
The second render pipeline may use the same main camera as first render pipeline or use another camera.  
<br/>
**Screenshots**  
Screenshot 1: start the sample  
Main window  
![image2020-6-16_10-56-24](https://user-images.githubusercontent.com/79114701/170795929-91e74182-8259-43f9-bd29-153ddf8277ba.png)  
<br/>
Second window  
![image2020-6-16_11-13-17](https://user-images.githubusercontent.com/79114701/170795946-cc5d53da-5226-4686-8933-2b0fd65b9119.png)  
<br/>
**Debug Menu**  
There are some options can be toggled on/off in the menus in the sidebar.  
![image2020-6-16_10-57-12](https://user-images.githubusercontent.com/79114701/170795966-7049fc49-7e29-4c7c-8056-c7a30fbb810e.png)  
<br/>
_**Second RenderPipeline**_  
_Enable second pipeline._ This is to create a second render pipeline for the scene in a second window. When click it again, it will close the second window as well as remove and delete the second render pipeline.  
_Use second camera._ When it's unchecked (default), the second render pipeline will use the same camera as the first render pipeline and you will see the same rendering result in both windows. Check it to create a different camera and used it for the second render pipeline.  
<br/>
_**Features**_
This includes a list of features can be enable/disabled for current scene. The list might be extended in the feature when there are more features are added.  
This it for user to identify individual features and see if they function properly in each render pipeline. Usually the feature should function normal when the second render pipeline is disabled.  
_Enable Depth of Field._ Enable or disable depth of field for the first camera. Note: the second camera shouldn't be effected by this option.  
_Add/Remove Directional Light._ This is to add or remove a directional light in the scene. This directional light casts shadows.  
_Add/Remove Spot Light._ This is to add or remove a directional light in the scene. This directional light casts shadows.  
_Enable Skybox._ This is to enable or disable skybox for the scene.  
_Add/Remove IBL._ This is to add or remove an Image Base Lighting to the scene which will light the objects in the scene.  
<br/>
**Test Cases**  
_**Test Case 1: Start**_  
Start sample with second render pipeline on. The two windows should have same output (screenshot1).  
<br/>
_**Test Case 2:**_ Compare features with same camera  
Enable second render pipeline. And keep 'Use second camera' unchecked.  
Turn on and off each features in 'Features' menu.  
The output of each window should be same.  
<br/>
_**Test Case 3:**_ Compare features with different cameras  
Enable second render pipeline. And check 'Use second camera' option.  
Turn on and off each features in 'Features' menu.  
When 'Depth of Filed' is enabled, the first window should have depth of field enabled, but the second window shouldn't have any depth of field.  
For the spot light and directional light, it should have same effect with the lighting one different objects and also have generating shadows.  
<br/>
**Automation**  
N/A ATM - In the feature, we may capture screenshots for the two render pipelines (when they are using same camera) with different feature on and compare them.  
<br/>
**Platform Support**  
Currently, we are using a second window for the render of second pipeline. This is not supported by mobile platforms and console platforms.  
The supported platforms are: PC with DX12; PC with Vulkan.  
This sample may still run with other unsupported platforms. But there will be only one window.  
<br/>
<br/>



# MultiScene
**Description**  
The MultiScene sample creates two RPI scene with different content in each scene and there are two windows can render each of them independently.  
This sample is for validating feature graphics work properly in two separated scenes.  
 <br/>
**Screenshots**  
ScreenShot1 Main window which renders first scene  
![image2020-6-16_14-9-20](https://user-images.githubusercontent.com/79114701/170796276-fd42acb1-deb9-46ae-b335-308643d934ae.png)  
<br/>
Screenshot2 Second window which renders second scene  
![image2020-6-23_12-3-13](https://user-images.githubusercontent.com/79114701/170796294-5b0a7024-65dc-4e3a-b60e-e075b13f1987.png)  
<br/>
**Debug Menu**  
This is a button in 'Multi Scene Panel' to toggle on/off the second window.  
<br/>
**Test Cases**  
Currently, there is no specific control for this sample. We just need to make sure this sample run with supported platforms without issues.  
<br/>
**Automation**  
This sample can be run directly with command line -sample RPI/MultiScene.  
<br/>
**Platform Support**  
The second window will only open on Windows (both DX12 and Vulkan), Linux and Mac.  
<br/>
<br/>



# MultiViewSingleSceneAuxGeom
**Description**
This test is to validate that AuxGeom can send some draws to all windows in a scene and others to only certain windows. The test opens a second viewport that shows all the contents of the main viewport, plus some extra or repeated parts. For more info on what the draws are see the AuxGeom sample page.  
<br/>
**Debug Menu**  
No Debug Menu.  
<br/>
**Test Cases (with expected results and screenshots)**  
Main Viewport Contents  
![MainViewContents](https://user-images.githubusercontent.com/79114701/170796485-f9c0d2a7-e390-4fc1-aec2-17546bd6d147.png)  
<br/>
Secondary View Contents  
![SecondaryView](https://user-images.githubusercontent.com/79114701/170796543-c62be749-6107-4cf9-8a79-97d8bc8c3cd5.png)  
<br/>
**Platform Support**  
Should run on PC DX12, PC Vulkan, & Mac.  
<br/>
<br/>



# Readback  

**Description**  
This example shows how to use the readback feature. It creates a raster pass that renders a pattern to a texture, that texture is then readback to the host memory. Once the readback is complete, the texture is reuploaded to device memory to be shown on screen.  

**Debug Menu**  
The Readback sample can be accessed by using AtomSampleViewer's Samples→RPI/Readback menu.  
Some options can be tweaked in the sidebar's menu.  
 - **Width** change the width of the texture to be readback.  
 - **Height** change the height of the texture to be readback.  

To trigger the readback cycle, you must press the readback button in the sidebar.  
Additionally, once a readback has been completed, the sidebar will show some information regarding the texture, such as its size, its format, and its size.  

**Screenshots**  
![Readback result](https://user-images.githubusercontent.com/1039134/185429083-4faf736b-38a1-4716-8fbb-430c919bf3e2.png)  

**Automation**  
The automation test for this sample is o3de-atom-sampleviewer/Scripts/ReadbackTest.bv.lua  

**Platform Support**  
The sample should work on all platforms.  

# RenderTargetTexture
**Description**  
This example shows how to use a render target as a texture for a mesh's material. It create a raster pass at runtime which output a persistent color render target. Then set the render target as a texture for a standard PBR material which used for a mesh instance.  
<br/>
**Debug Menu**  
The RenderTargetTexture sample can be accessed by using AtomSampleViewer's Samples→RPI/RenderTargetTexture menu. The sample has a debug menu on the right side screen.  
![image2022-4-11_15-57-55](https://user-images.githubusercontent.com/79114701/170796680-117895b6-4d40-4dec-a4b2-67f9ee1c2f46.png)  
<br/>
**_Next Frame:_** switch to render the next frame to the render target. The frame will be looping from 1 to 4  
**_Show Preview:_** show the preview of the render target at the left bottom of the screen.  
**_Update Per Second:_** the sample will switch to next frame automatically every one second.  
**_Current frame:_** the index of current frame. The value ranges between 1 to 4.  
<br/>
**Screenshots**  
Frame 1  
![image2022-4-11_15-58-11](https://user-images.githubusercontent.com/79114701/170796757-2911fe9c-d3da-4563-aed3-43f9ad79d8b4.png)  
<br/>
Frame 2  
![image2022-4-11_15-58-29](https://user-images.githubusercontent.com/79114701/170796763-737acc1b-6be2-43a6-8dbb-38ad1711ffd3.png)
<br/>
Frame 3  
![image2022-4-11_15-58-53](https://user-images.githubusercontent.com/79114701/170796766-6564e21b-5425-4c1c-a2b6-0d67d0de1349.png)
<br/>
Frame 4  
![image2022-4-11_15-59-10](https://user-images.githubusercontent.com/79114701/170796778-b3929cab-bae6-4406-a90f-83f16986e9b3.png)
<br/>
**Automation ** 
The automation test for this sample is o3de-atom-sampleviewer/Scripts/[RenderTargetTexture.bv](http://rendertargettexture.bv/).lua  
<br/>
**Platform Support  **
The sample should work on all platforms  
<br/>
<br/>
# RootConstants
**Description**  
This samples demonstrates the use of root constants to pass information quickly from CPU to the shader. It uses root constants to pass two parameters: a transformation matrix and a material index. The object matrix is update every frame so meshes rotate around their axis. The "material" in this example is just a simple color. Each mesh have it's own color that doesn't change.  

There's no SRG updates after initialization.  
<br/>
**Debug Menu**  
Camera control with the mouse and keyboard.  
<br/>
Test Cases (with expected results and screenshots)  
All three meshes should be spinning.  
![LumberyardLauncher-2020-06-11-23](https://user-images.githubusercontent.com/79114701/170797020-6f2cce9e-152c-487f-84d0-49e06f83809e.gif)  
<br/>
**Platform Support**
DX12, Vulkan and Metal  
<br/>
<br/>



# SceneReloadSoakTest  
**Description**  
This test's goal in life is to crash! It loads a bunch of objects, updates their materials every frame, unloads all the objects, and repeats this process forever. The test uses varying delays each cycle to try and discover timing-sensitive issues. In theory this test should be able to run indefinitely, but it has been known to discover stability issues and crash within seconds.  
<br/>
_**Important Note**_ This test causes the screen to flash a lot. If you are sensitive to flashing lights, consider asking someone else to run this test case. Even if you aren't particularly sensitive, don't stare at it for long, you might feel nauseous ... seriously.  
<br/>
**Debug Menu**  
n/a  
<br/>
**Test Cases (with expected results and screenshots)**  
_**Test Case 1**_  
1 Run the RPI/SceneReloadSoakTest.  
2 There should be no errors, warnings, or asserts.  
3 There will be 125 objects displayed, and they will all flicker on and off. (Don't stare at it! See the warning above)  
4 You should see some oscillating colors on the objects at times; though it won't happen on every cycle.  
5 Go get some coffee.  
6 Come back in 5 minutes. If the test is still running, consider it passed.  
7 Feel free to soak it longer than 5 minutes if you want to.  
![BaseViewer_FMiqt8fXhS](https://user-images.githubusercontent.com/79114701/170797969-3a5400fd-86e2-4b9c-b6d5-d44d78e797f2.png)  
<br/>
Note the camera angle has changed since these screenshots were taken, but the basic idea is the same.  
**Metrics**  
n/a  
<br/>
**Automation**  
There is an automated test case that soaks just for a few seconds.  
<br/>
(Maybe at some point we could make the script soak for longer when running on Jenkins, but we don't want to make developers wait that long locally, and we don't currently have a way for the tool to detect whether it's running on Jenkins or not).  
<br/>
**Platform Support**
This should work on all platforms  
<br/>
<br/>



# StreamingImage
**Description**  
StreamingImage sample can be accessed by using BaseViewer's Samples → RPI/StreamingImage menu.  
In Atom, immutable textures which are usually created from asset files converted by image files are called streaming image. They usually contains mipmap data which can be streaming in after the textures are created and used at runtime. In Atom's RPI library, StreamingImage represents on streaming image object and StreamingImageAsset is the asset type for streaming image.  
<br/>
This StreamingImage sample is to test, profile and visualize streaming image's streaming process as well as testing the streaming image's hot reloading function.  
<br/>
This sample does:  
1 Load, create, stream and render some images which include power-of-two (POT) sizes and non-power-of-two (NPOT) sizes.  
2 Create two 3d images and render them on screen.  
3 StreamingImage hot reloading test.  
<br/>
**Screenshots**  
Screenshot 1. Streamed image view.  
![image2020-6-12_11-27-26](https://user-images.githubusercontent.com/79114701/170798117-b8d69e10-ba9e-4bf0-81cb-5d8b129dab9a.png)  
<br/>
Screenshot 2. 3d image view.  
![image2020-6-12_11-45-40](https://user-images.githubusercontent.com/79114701/170798134-022be7d2-ce0e-498d-945c-ad6a21fe6f40.png)  
<br/>
_**Streamed Images**_  
There are 40 images will be loaded from StreamingImageAsset and created when sample started. After the images are created, their high level mipmaps will be streamed in.  
<br/>
The are also rendered on the screen when they are created even before all the mips are streamed in. There is time and memory profile data will be shown in the Streaming Profile menu in the side bar. Check the Debug Menu section for details.  
The files of these images are located under \dev\BaseViewer\Textures\Streaming folder. The first 36 image files are streaming0.dds - streaming5.dds, and these files have POT sizes. The last 4 image files are streaming0.png~streaming3.png. These files have NPOT sizes.  
<br/>
The layout of how each image is rendered on the screen:  
![image2020-6-12_12-31-17](https://user-images.githubusercontent.com/79114701/170798169-0b6520ad-3806-4d64-8139-98e28f5cfb61.png)  
<br/>
_**3D images**_  
This sample creates two 3d images and render them on the screen when "3d image view" is turned on by using "View 3d Images" button in side bar menu.  
The first images contains 7 slices which each slice are copied from 2d images which are created from file and have same sizes.  
The second images contains 3 slices which are single color images.  
The render of these two 3d images are render each of its slices on the screen.  
<br/>
_**StreamingImage Hot Reloading Test**_  
The sample initially loads an image reloadtest.dds and render it on the screen (the top left image in default view). When user click the "Switch Texture" button in the side bar menu, it will overwrite reloadtest.dds by using streaming3.dds or streaming11.dds. Because of this overwrite, AccessProcessor (AP) will detect file change with reloadtest.dds and reprocess this file. Once the BaseViewer receives the asset changed event from AP, the sample will create the StreamingImage and the reloadtest.dds rendered on the screen will be updated.  
<br/>
**Debug Menu**  
This example has a side bar menu with some controls over the example.  
![image2020-6-12_11-22-29](https://user-images.githubusercontent.com/79114701/170798269-142b0a5e-6a8a-4d33-8698-d85fbcf496a7.png)  
<br/>
_**Image type view**_  
The button under this section can switch the current display between render streamed images (default) or 3d images.  
_**Hot Reload Test**_  
The button "Switch texture" will copy streaming3.dds or streaming11.dds to reloadtest.dds by turns. Once the button is clicked, the reloadtest.dds rendered on the screen will be updated after few seconds.  
_**Streaming Profile**_  
The section provides some information about the image streaming process.  
_**Streaming Image Count**_  
The total number of images which are loaded and streamed in when start this sample.  
_**Load and Create Images**_  
The total time of load all the image assets (which are required by creating the StreamingImage objects) and create StreamingImage objects. This doesn't include the time of loading images' high resolution mipmaps which are not required for creating StreamingImage objects.  
_**Create Images**_  
The total time of creating StreamingImage objects only. This time is included in 'Load and Create Images'.  
_**Streaming Image Mips**_ 
The total time of streaming in all the mipmaps of all the images. This includes the time of load image mipmap assets from disk to cpu memory then upload them from cpu memory to gpu memory.  
_**Initial Image Memory**_
The total memory of the StreamingImages after they are created. This doesn't include the high resolution mipmaps. (Note: due to the NPOT images which don't have mipmaps, this number is larger than it usually be)  
_**Final Image Memory**_
The total memory of all the StreamingImages after all their mipmaps are streamed in.  
<br/>
**Test Cases**  
_**Test Case 1: Start sample**_  
Start the RPI/Streaming Image sample and there shouldn't be any errors or warnings.  
The screen should look like the screenshot 1 after the example started and all images loaded.  
<br/>
_**Test Case 2: Display 3d Images**_  
Click the "View 3D images" button under Image Type View menu in side bar.  
The screen should be same as screenshot 2 and the Button's text changed to "View Streamed Images".  
Click the same button again, the screen will change back to the screenshot 1.  
<br/>
_**Test Case 3: StreamingImage Hot Reloading**_  
Click "Switch texture" button.  
Wait for few seconds and the image for reloadtest.dds on the screen should be changed.  
<br/>
Repeat the process, the image will be switching between these two images:  
![image2020-6-12_11-53-55](https://user-images.githubusercontent.com/79114701/170798463-1b796dfd-8007-404d-aa1e-3f61b532a5ae.png)  
<br/>
![image2020-6-12_11-54-2](https://user-images.githubusercontent.com/79114701/170798469-8addea5e-8604-41c2-961f-ba82c3010088.png)
<br/>
**Metrics**  
TBD  
<br/>
**Automation**  
N/A.  
<br/>
We may add automation in the future to:
<br/>
1 Capture a screenshot (without imgui menus) after certain seconds after the example started when all textures loaded and streamed in. This is to test all the textures can be loaded properly within certain amount of time.  
2 Capture a screenshot in 3d image view.  
3 Capture a screenshot after certain seconds when trigger hot reloading for certain seconds. This is to test that hot reloading is functional.  
<br/>
_**Limitation**_  
The Streaming image hot reloading function will only work with BaseViewer application but not BaseViewer launchers. This is because the hot reloading requires connection with AssetProcessor which launchers won't have the connections.  
<br/>
**Platform Support**  
This example should work on any supporting platforms.  
<br/>
<br/>


