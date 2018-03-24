# Planet Atmosphere Shader

The planet atmosphere shader can be found by selecting the __Planet Atmosphere__ object and by heading over to the Node Editor.

There, you will see this node group:

![atmosphereshader](https://cdcarswell.files.wordpress.com/2018/03/planetatmoshader.png)

# __OUTPUTS__

## Shader
Volumetric output for the shader.

# __INPUTS__

## Color
Main color of the atmosphere.

## Absorption color
Creates the sunset reddening effect of the atmosphere due to refraction. This is essentially a volume absorption node mixed in with the scatter. The color of this effect can be adjusted with this setting.

### Absorption
Amount of absorption effect.

## Density
Density of the atmosphere. Controls how thick the atmosphere is.

## Emission strength
Controls the amount of light emitted by the atmosphere. Not physically realistic, but helps get more light in shadowed areas and, at larger values, can generate a stylistic effect.