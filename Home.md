# Pixel Wizardry

* Below is a list of all the finished shaders inside Pixel Wizardry, along with a thorough explanation and example for each. These can be used for any graphic in the game. Simply define them in your respective Defs' shaderType field in XML either via a PatchOperation or in your own custom def directly.

### Linear Dodge (Add)
> Looks at the color information in each channel and brightens the base color to reflect the blend color by increasing the brightness. Blending with black produces no change.
* So, any graphic (Texture2D for the sake of less explanation) this shader is applied to will, itself, act as a blending layer on top of any pixels underneath. The final color you see on the screen will be an added combination of the RGB values of the texture this shader is applied to and the RGB values of any pixel directly underneath the texture.

### Linear Dodge (Add) Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Subtract
> Looks at the color information in each channel and subtracts the blend color from the base color. In 8- and 16-bit images, any resulting negative values are clipped to zero.
* Any graphic with this shader defined will be much darker than whatever color the texture originally was as the RGB values of each pixel in the background are subtracted by the RGB values of each pixel in the texture.

### Subtract Pulse
* Same as above but with configurable pulse speed and intensity properties.

### Screen
> Looks at each channel’s color information and multiplies the inverse of the blend and base colors. The result color is always a lighter color. Screening with black leaves the color unchanged. Screening with white produces white. The effect is similar to projecting multiple photographic slides on top of each other.
* Any graphic with this shader will function very similar to Linear Dodge, however, the whites won't be as intense or... blown out.

### Screen Pulse
* Same as above but with configurable pulse speed and intensity properties.