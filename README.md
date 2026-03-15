# refshading
 Project 02: Reflection + Refraction+ Fresnel effects with Normal Maps

Submissions	Due: Feb.23

Normal decoding is the first must step where it will remap from 0,1 to -1,1 which is giving true surface normal N

Before calculating the reflection, refraction, and fresnel, in this case, index of reflection (IOR) need to be calculated first using the following formula:
- glass IOR can be manipulated dinamically according to the mouse X position
- the ratio of refractive indices (ETA) between two media the light ray is crossing can be calculated by dividing the first medium (in this case air which is close to 1) and second medium (glass)
- incident can be calculated by negating the view direction

Reflected ray direction is calculated using the following equation:
`ReflectRayDir = 2 * (N.V) * N - V`
where N is the surface normal, V is the view direction

Refraction ray direction using Snell's Law can be calculated as follows:
- the discriminant to indicates whether ray can pass through or not. For an example if the value is less than zero then we will have total internal reflection and ray cannot exit and fully reflect.
- if the discriminant more than zero, then Fresnel function will refract the ray

Fresnel function takes surface normal, incident vector, refractive index being left (n1) and the refractive index being entered (n2)
- Schlick's approximation decides how much of the light reflects vs. transmits. At grazing angles (edge-on view) nearly everything reflects. At straight-on view only a small fraction reflects

UV Offsetting:
- both reflection and refraction are faked by offsetting the UV coordinates used to sample the environment and background textures.
- The XY components of reflDir / refractDir push the sample point sideways, simulating where the ray would land on a virtual plane behind/in-front of the surface

Final compositing:
- Fresnel mixes reflection/refraction
- KtAlpha blends that with opaque surface shading
- objectAlpha composites the whole object over the scene background.


REFERENCE:
- VIZA 656 slides
- [Website Blog](https://blog.demofox.org/2017/01/09/raytracing-reflection-refraction-fresnel-total-internal-reflection-and-beers-law/)

HOW TO COMPILE:
- copy and paste the js files into the ThreeJS environment project

Problem Description:

The goal of this project is to extend 2.5D image synthesis using normal maps by simulating reflection and refraction effects combined with Fresnel behavior. Students will create the visual appearance of transparent or reflective materials by interacting with background or environment maps, without relying on full three-dimensional geometry.

Through this project, students will gain experience with view-dependent effects and environment-based shading, learning how surface normals influence reflected and refracted directions. The project emphasizes the conceptual understanding of optical phenomena and their shader-based approximation using normal maps.


Summary of minimal requirements: Students must implement a WebGL-based shader (using either ShaderToy or WebGL with JavaScript) that uses a normal map to produce:

Reflection using background or environment maps
Refraction using background or environment maps
Fresnel-based blending between reflection and refraction
The rendering can only allow a limited view, since the surface is defined only by a normal map and does not include full 3D geometry. The light source or other elements can be dynamically changed. Emphasis should be placed on correct normal decoding, direction computations, and stable visual behavior under changing view or lighting conditions.


Project Submission:

Projects must be submitted to both the class website and the shared Google Drive. Students must provide:


The complete source code for the shader and supporting WebGL or ShaderToy setup.
A short video or animated capture demonstrating dynamic effects such as changing light direction, reflection, or refraction behavior.
A brief written description explaining the shader logic, Fresnel formulation, and how normal maps are used to control reflection and refraction.
Submissions should emphasize physical plausibility, clarity of implementation, and thoughtful use of normal maps rather than visual complexity.