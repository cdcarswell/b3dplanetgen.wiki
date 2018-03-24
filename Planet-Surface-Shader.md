# Planet Surface Shader

The planet surface shader can be found by selecting the __Planet Surface__ object and by heading over to the Node Editor.

There, you will see this node group:

![planetshader](https://cdcarswell.files.wordpress.com/2018/03/planetsurfaceshader.png)

# __OUTPUTS__

## BSDF
A BSDF shader output to connect to the Surface Material Output. Use this for final rendered output.

## Diffuse
A diffuse shader output to connect to the Surface Material Output.

## Glossy
A glossy shader output.

## Emission
A non-shaded preview to quickly view the land masses and to make quick edits/adjustments.

## Volume
Use this for a gaseous planet.

## Color
Color output for custom shader use.

## Displacement
Displaces the object using microdisplacement.

# __INPUTS__

## Colors
Color 1,2,3,4,5 define the colors to be applied to the planet. Colors are applied based on generated height. __Color 1__ corresponds to the lowest height (such as sea level) while __Color 5__ corresponds to the highest peaks on the planet. A set of colors (Blue -> Green -> Brown -> White) is chosen by default.

## Diffuse Roughness
This value changes the roughness of the diffuse shader in the node group. Higher values result in generally more "flatter" shading.

## Glossy Roughness
This value adjusts the roughness of the glossy reflections of the ocean (if present). Smaller values have more sharp reflections, and larger values have a more matte appearance.

## IOR
Index of refraction for the planet surface. An object will tend to reflect more light at its edges than at its center, and the amount of this effect is measured using its *index of refraction (IOR)*. A default value of 1.450 is selected.

## Anisotropy
Creates reflections that are directionally dependent. This creates a similar appearance to brushed steel and is mostly for effect.

### Anisotropic Rotation
Changes the angle of anistropic reflections.

## Volume

In order to use volume, please remember to connect the "Volume" output to the Volume Material Output and be sure that nothing is connected to Surface material output.

### Density
Affects the density of the volumetric planet.

### Anisotropy
Anisotropy of the volumetric planet. This makes the volume behave differently depending on the direction of incoming light.

### Scatter/Absorption
Mixes between amount of scatter and absorption influence. 0.0 is 100% scatter and 1.0 is 100% absorption.

### Add Absorption
Add an additional absorption effect. Lightens the colors.

### Emission Strength
Controls the overall light emission of the volume.

## Hue, Saturation, Value
Controls the hue, saturation, and value of the planet. Uses an HSV node to accomplish this.


## Normal
Affects the normals of the shaders. A normal map can be plugged in here to get more displacement.

## Tangent
Affects the axis on which the anisotropic reflections appear.

## Base Scale
This determines the global scaling of the generated textures.

## Base Features

### Type A, Type B, Type C
These are very large scale features, used for defining the general topography of the planet. Mix between the three types to get varying results.

### Ridges, Ridges Definitions
These add small aligned ridges to the planet and change the overall texture. Gives a "scraped" effect to the planet surface. Can be useful for very weathered, eroded planets with limited atmosphere.

## Middle Features

### Granularity
Adds medium-sized noise to break up static patterns.

### Weathering
Subtracts medium-sized noise to create a weathered, eroded appearance. Helpful for defining coastlines.

## Macro

### Continents A, Continents B
Useful for quickly forming large land masses which are separated by ocean.

### Islands A, Islands B
Breaks up large land masses into smaller islands.

### Ocean
Turns the lowest heights of the planet into ocean, and applies an ocean material.

### Polar Ice Caps
Applies polar ice caps to the top and bottom of the planet.

## Micro

### Medium Ridges
Adds small-to-medium size ridges to the planet.

### Small Ridges
Adds small-size ridges to the planet.

### Medium Cells
Adds medium-level voronoi cells to the planet. Gives a cracked appearance.

### Small Cells
Adds small-size voronoi cells. Adds more smaller cracks and weathered appearance.

### Tiny Cells
Adds very small-size voronoi cells. Useful for very detailed rocky planets, mountains, etc.

## Touchup

### Height Contrast
Expands or contracts the height range of the planet.

### Height Scale
Multiplies the overall height of the planet.

### Height Offset
Increases or decreases the overall height of the planet.

## Height Map Override
If you have a custom height map, you can plug an image texture in here to get the desired heightmap with auto-calculated colors.

### Height Map Influence
Mix between custom heightmap and procedurally-generated heightmap.

## Preview Land Masses
Sends a quick non-shaded preview of the generated heightmap to the BSDF output.