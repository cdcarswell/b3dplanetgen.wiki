# Introduction

When you load the b3dplanetgen.blend file into blender, you should see the following screen, or something similar:

![screen](https://cdcarswell.files.wordpress.com/2018/03/screen.png)

To get started, make sure the __Planet Surface__ object is selected in the Outliner.

![outliner](https://cdcarswell.files.wordpress.com/2018/03/outliner.png)

# Planet Surface Shader
Go the node editor and you should see the planet surface shader node group:

![planetshader](https://cdcarswell.files.wordpress.com/2018/03/planetsurfaceshader.png)

The shader is set up so that work is done from top to bottom, with large scale details being applied first and then smaller scale details are applied in sequence.

Play around with the values until a suitable combination is found. If you need a detailed explanation of what each slider does, go to [this wiki page](https://github.com/cdcarswell/b3dplanetgen/wiki/Planet-Surface-Shader).

# Planet Clouds Shader

Go back to the Outliner and select the __Planet Clouds__ object. The node editor should now display the planet cloud shader node group:

![cloudshader](https://cdcarswell.files.wordpress.com/2018/03/planetcloudshader.png)

Some tips:
* Less __Brightness__ makes the clouds more transparent/soft
* Changing __Base Scale__ and __Turbulence__ gives a cloud movement effect for animations
* __Density__ affects how close clouds are packed together, while __Thickness__ affects the amount of displacement of the clouds.
* __Thickness__ should be kept small (around 0.05) for realistic results.

# Planet Atmosphere Shader

Now, select the __Planet Atmosphere__ object. The node editor should now display the planet atmosphere shader node group:

![atmosphereshader](https://cdcarswell.files.wordpress.com/2018/03/planetatmoshader.png)

Please note that the __Absorption__ slider affects the amount of reddening due to atmospheric refraction (such as a sunset effect). This color can be adjusted to any other color than red.

# Lighting
The scene is lit with a Sun lamp, and its direction can be modified by just rotating the lamp at an appropriate angle.

# Finishing up
If you're finished setting up the planet, you can now put it in any scene you want. Render it out, and you're done!

### A note about samples
A minimum of 20 samples should be used for acceptable results. 50 to 100 samples (or more) are recommended for final renders.