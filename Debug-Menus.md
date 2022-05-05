# CPU Profiler

**Version History**
v1.00 - Initial Documentation

**Description**
The Cpu Profiler, found under the menu "Profile → Cpu Profiler," provides CPU timing information including the time spent working on RHI threads and time spent waiting on the GPU to finish its work. Currently the timing is very static; nothing dynamic (passes, scopes, etc) will be timed nor displayed. The values displayed are instantaneous and represent the timings from the frame prior to rendering the values. Work may need to be done in the future to allow smoothing of the data.

![image2020-6-18_9-52-39](https://user-images.githubusercontent.com/79114701/167022855-3f3818db-89bb-47ad-b9a4-be699350ef90.png)

**Test Cases**
Since the data is not smoothed out over frames, some tests may require examining a single screenshot of the panel as opposed to just looking at it live.

_Test Case 1_ - 
Ensure that the Cpu Profiler window can be displayed by choosing "Cpu Profiler" menu item under "Profile".

_Test Case 2_ - 
Ensure that the Cpu Profiler window displays the same way (other than the specific numbers) for every RHI. Some RHIs (like Vulkan on mobile) may have a different set of items under "Queue Executes"

_Test Case 3_ - 
Ensure that none of the numbers are "wildly" out of bounds.
* No timing value should be larger than "Frame to Frame Time"
* The sum of all "Frame Scheduler" values should be less than or equal to "Frame to Frame Time"

**Platform Support**
All platforms should support displaying the profiler.


# Culling Debug Window

# GPU Profiler

# PassTree

# TransientAttachmentProfiler
