
# Tag, You're It!

***

## NormalMappingBasic 

`NormalMappingBasic`(yes, I should've renamed it) is a quick test to get the shader working and to use as a sandbox to try different image processing workflows. This application is responsible for:
- Lighting and shading the walls
- Running different image processing steps on the input image (desaturation, contrast, etc)
	- This demo uses static images that are representative of the final feed
- Mapping the gradient to the input image
- Comping the colored image into the final diffuse contribution for the wall 


***

## Dependencies
- Cinder >= 0.9.3 - [Download](https://libcinder.org/download) - [Source](https://github.com/cinder/Cinder)

***

## Project Structure

### Header Files

- Nothing to see here

### Shaders

- `shader.vert`
	- Forwards vertex positions and texture coordinates to the fragment shader, calculates viewspace tangent, bitangent, and normal for per-pixel lighting
- `shader.frag`
	- Performs the per-pixel lighting and the diffuse compositing workflow (desaturation, color lookup, and blending)

### Source Files

- `NormalMappingBasicApp.cpp`
	- Sets up the 3d objects and draws. Most of the interesting work is done in the fragment shader, so this is really just scaffolding

### Other Files

The textures used for the different wall types and the stand-ins for the camera feed can be found in the `assets` folder, along with the shaders

***

Questions, comments, diatribes? Send me an email (seth@goindiebro.com) and let me know what's up!