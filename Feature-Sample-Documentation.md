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

# DiffuseGI

# Exposure

# LightCulling

# Parallax

# Shadow

# ShadowedBistro

# SkinnedMesh

# SSAO

# SSR

# Tonemapping

# Transparency

