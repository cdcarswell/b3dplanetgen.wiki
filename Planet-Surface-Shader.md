# Planet Surface Shader

The planet surface shader can be found by selecting the __Planet Surface__ object and by heading over to the Node Editor.

There, you will see this node group:

![planetshader](https://cdcarswell.files.wordpress.com/2018/03/b3dplanetgen.png?w=370&h=)

## Colors

Color 1,2,3,4,5 define the color to be applied to the planet, based on height. __Color 1__ corresponds to the lowest height (such as sea level) while __Color 5__ corresponds to the highest peaks on the planet. A set of colors (Blue -> Green -> Brown -> White) is chosen by default.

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

In order to use volume, please remember to connect the "Volume" output to the "Volume" Material Output and be sure that nothing is connected to "Surface" material output.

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


