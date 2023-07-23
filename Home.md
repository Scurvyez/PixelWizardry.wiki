# Pixel Wizardry

* Below is a list of all the finished shaders inside Pixel Wizardry, along with a thorough explanation and example for each. These can be used for any graphic in the game. Simply define them in your respective Defs' shaderType field in XML either via a PatchOperation or in your own custom def directly.

***

# New Shader Properties (shaderParameters in XML)
### _PulseSpeed
* Controls the speed or pace at which the effects of the specified shader oscillate. (Pulse shaders)
### _PulseAmplitude
* Controls the intensity at which the effects of the specified shader oscillate. (Pulse shaders)
### _OscillationSpeed
* Controls the speed or pace at which the effects of the specified shader oscillate. (Non-pulse shaders)
### _HueLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Hue.
### _SaturationLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Saturation. (0.0 = grayscale, 1.0 full color)
### _ValueLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Value. (0.0 = black, 1.0 = full color)

***

### Linear Dodge (Add)
> Looks at the color information in each channel and brightens the base color to reflect the blend color by increasing the brightness. Blending with black produces no change.
* So, any graphic (Texture2D for the sake of less explanation) this shader is applied to will act as a blending layer on top of any pixels underneath. The final color you see on the screen will be an added combination of the RGB values of the texture this shader is applied to and the RGB values of any pixel directly underneath the texture.

### Linear Dodge (Add) Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Subtract
> Looks at the color information in each channel and subtracts the blend color from the base color. In 8- and 16-bit images, any resulting negative values are clipped to zero.
* Any graphic with this shader defined will be much darker than whatever color the texture originally was as the RGB values of each pixel in the background are subtracted by the RGB values of each pixel in the texture.

### Subtract Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Screen
> Looks at each channel’s color information and multiplies the inverse of the blend and base colors. The result color is always a lighter color. Screening with black leaves the color unchanged. Screening with white produces white. The effect is similar to projecting multiple photographic slides on top of each other.
* Any graphic with this shader will function very similar to Linear Dodge, however, the whites won't be as intense or... blown out, but the colors will be slightly amplified in brightness.

### Screen Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Multiply
> Looks at the color information in each channel and multiplies the base color by the blend color. The result color is always a darker color. Multiplying any color with black produces black. Multiplying any color with white leaves the color unchanged. When you’re painting with a color other than black or white, successive strokes with a painting tool produce progressively darker colors. The effect is similar to drawing on the image with multiple marking pens.
* As Adobe's definition suggests, similar to Subtract, this shader will make the texture darker as it accounts for the pixels underneath it as well. Multiplying more and more RGB values will eventually get you to just black.

### Multiply Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Linear Burn
> Looks at the color information in each channel and darkens the base color to reflect the blend color by decreasing the brightness. Blending with white produces no change.
* Exactly as it says once again. The combined RGB values of each pixel in the texture are darkened by the RGB value of the pixel directly underneath. The effect of this shader is more intense than Multiply, producing darker shades overall.

### Transparent RGB To Black
* This turns the final color displayed for each pixel in our texture to pure black while still retaining full transparency values (alpha channel).

### Transparent Pulse
* Color-wise, this shader functions exactly like RimWorld's vanilla Transparent shader but adds functionality to make the texture pulse in and out to produce a fade-in/out effect.

### Transparent RGB To Grayscale
*Similar to the Transparent RGB To Black shader above, this shader will desaturate every pixel in the texture leaving only the grayscale color values behind for each pixel while retaining all transparency.

### RGB To HSV
* This shader converts the texture's RGB channels to HSV (Hue, Saturation, Value) allowing control over those specific values over time in-game.