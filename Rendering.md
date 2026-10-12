# Rendering

## Visual
In the Visual window, you can tune several parameters to improve your visualization.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226549498-69c7555c-dbe0-404e-ae1e-d3a5590e3460.png" width="400">
</p>

Vsync is short for Vertical Sync which is a boolean to control if it should wait to render next frame until the current one has been fully drawn to screen. It is activated by default and can be disable if you want to control the performance in FPS.

You can choose Camera mode between Orthographic and Perspective and change the field of view for the latter, you can also change the background color and saturation.

Temporal effects is a package feature which includes temporal anti-aliasing and optional motion blur. 

You can tune the following Screen Space Ambient Occlusion (SSAO) parameters: Intensity, Radius, Bias. These parameters are important to play with to properly describe shadow in cavity for example.

You can also change the Depth of Field to create some blur effect. Note that the focus of your camera can be changed by double clicking on a specific atom.

Tonemapping: VIAMD internally uses an ad-hoc physically based lighting model with photometric units as floating point numbers that needs to be mapped to the display range (0-255). The tonemapper controls performs this operations and can be configured using parameters such as exposure and gamma to control the curve.

Ticking the box will display the simulation box in the spatial view. You can adjust the width and line color.

## Screenshot
The screenshot button will allow you to take a jpg, png or bmp of your 3d view.

## Settings
Settings allow you to adjust the font size.
