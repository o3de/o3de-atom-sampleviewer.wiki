# CPU Profiler

******Version History******:
v1.00 - Initial Documentation

**Description**:
The Cpu Profiler, found under the menu "Profile → Cpu Profiler," provides CPU timing information including the time spent working on RHI threads and time spent waiting on the GPU to finish its work. Currently the timing is very static; nothing dynamic (passes, scopes, etc) will be timed nor displayed. The values displayed are instantaneous and represent the timings from the frame prior to rendering the values. Work may need to be done in the future to allow smoothing of the data.

![image2020-6-18_9-52-39](https://user-images.githubusercontent.com/79114701/167022855-3f3818db-89bb-47ad-b9a4-be699350ef90.png)

**Test Cases**:
Since the data is not smoothed out over frames, some tests may require examining a single screenshot of the panel as opposed to just looking at it live.

_Test Case 1_ - 
Ensure that the Cpu Profiler window can be displayed by choosing "Cpu Profiler" menu item under "Profile".

_Test Case 2_ - 
Ensure that the Cpu Profiler window displays the same way (other than the specific numbers) for every RHI. Some RHIs (like Vulkan on mobile) may have a different set of items under "Queue Executes"

_Test Case 3_ - 
Ensure that none of the numbers are "wildly" out of bounds.
* No timing value should be larger than "Frame to Frame Time"
* The sum of all "Frame Scheduler" values should be less than or equal to "Frame to Frame Time"

**Platform Support**:
All platforms should support displaying the profiler.


# Culling Debug Window

**Description**
The Culling Debug Window lets you see what the culling system is doing in real time, as well as toggle some debugging variables.

See Render Culling feature documentation for a more detailed description of the current state of the culling system. It is a work in progress and subject to change.

The Culling Debug window should look something like this:
![image2020-6-25_11-4-45](https://user-images.githubusercontent.com/79114701/167023651-dbe37b61-522f-4197-9282-7ab6ac957b6d.png)
There are stats displayed for each view, showing how many objects are visible over how many total objects are in that view. When culling is enabled, the number of visible objects will go down as non-visible objects are removed from the draw lists by the culling system.

**Test Cases**
For all of these test cases, unless otherwise noted, open up the Features/ShadowedBistro sample to begin, and then open up the Culling Debug Window. The ShadowedBistro sample is a good scene that has lots of objects and many views.

Since the ShadowedBistro sample is subject to change at any time, none of these tests require specific numbers to pass. We are just verifying that the basic behavior is intact.

_Test Case 1: basic window behavior_
Ensure that the Culling Debug window opens and closes via the "Culling"→"Culling Debug Window" menu item.

Ensure the window is resizable, and that scrollbars appear and scrolling works when the window is small.

_Test Case 2: basic frustum culling_
Ensure "Enable Frustum Culling" is checked and "Freeze Frustums" is unchecked.

Maneuver the camera so it is above the scene (using WASD + shift to move faster).

Point the camera at the sky, observe the number of visible objects, and then point the camera at the middle of the scene, and observe the number of visible objects. There should be fewer visible objects when pointing the camera at the sky.

Note: the number of visible objects in the SpotLightShadowViews will not change even if the camera moves. This is normal.

_Test Case 3: verify we can enable/disable frustum culling_
Toggle "Enable Frustum Culling" off.

The number of visible objects should go to the maximum.

Toggle "Enable Frustum Culling" back on.

The number of visible objects should go back down to the previous number.

_Test Case 4: verify we can freeze the frustums for debugging purposes_
Toggle "Freeze Frustums" on.

Move the camera away from the current position. Observe that there is a wireframe frustum drawn on the screen, extruding from where the camera used to be. Observe that objects outside of that frozen frustum are not visible, and that the number of visible objects stays constant. Toggle "Freeze Frustums" back off. Observe that the frozen wireframe frustum disappears, and that culling behavior goes back to normal.

Note: objects that have any part of their bounding box partially intersecting the frustum will still draw in their entirety. This is normal. For now, we just need to verify that objects well outside the frozen frustum are not drawn.

Note: the frozen frustum debug drawing is currently a little wonky: the solid portions of the frustum clip against the far and near planes, creating odd looking clipping artifacts. Ignore them for now.

_Test Case 5: verify debug drawing_
Toggle "Debug Draw" on.

Observe that yellow wireframe boxes are drawn around each renderable object.

Toggle "Show Bounding Spheres" on.

Observe that a gray sphere is drawn around each renderable object.

Toggle "Debug Draw" off, but leave "Show Bounding Spheres" on.

Verify that both the yellow boxes and gray spheres no longer render.

_Test Case 6: verify correct bounding volumes_
Restart BaseViewer. Open the RPI/Mesh sample, and open the Culling Debug Window.

Select materials/defaultpbr.azmaterial for the material, and select objects/shaderball_simple.azmodel for the model.

Toggle on "Debug Draw" and verify that the yellow box is a tight fit around the model:
![image2020-6-25_17-10-30](https://user-images.githubusercontent.com/79114701/167024181-8ec6233c-be69-441b-b18e-40217821f15f.png)

If the box is too big, or too small, report it as a test failure.

Next, toggle on "Show Bounding Spheres" and verify that the sphere is a tight fit around the yellow box:
![image2020-6-25_17-11-51](https://user-images.githubusercontent.com/79114701/167024227-c811f280-fc48-41c9-a392-097a4a5f61c1.png)

# GPU Profiler

# PassTree

# TransientAttachmentProfiler
