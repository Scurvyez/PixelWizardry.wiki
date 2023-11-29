### Linear Dodge (Add)
> Looks at the color information in each channel and brightens the base color to reflect the blend color by increasing the brightness. Blending with black produces no change.
* So, any texture this shader is applied to will act as a blending layer on top of any pixels underneath. The final color you see on the screen will be an added combination of the RGB values of the texture this shader is applied to and the RGB values of any pixel directly underneath the texture.
```xml
<graphicData>
    <shaderType>PWBlendLinearDodge</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### Linear Burn
> Looks at the color information in each channel and darkens the base color to reflect the blend color by decreasing the brightness. Blending with white produces no change.
* Exactly as it says once again. The combined RGB values of each pixel in the texture are darkened by the RGB value of the pixel directly underneath. The effect of this shader is more intense than Multiply, producing darker shades overall.
```xml
<graphicData>
    <shaderType>PWBlendLinearBurn</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### Multiply
> Looks at the color information in each channel and multiplies the base color by the blend color. The result color is always a darker color. Multiplying any color with black produces black. Multiplying any color with white leaves the color unchanged. When you’re painting with a color other than black or white, successive strokes with a painting tool produce progressively darker colors. The effect is similar to drawing on the image with multiple marking pens.
* As Adobe's definition suggests, similar to Subtract, this shader will make the texture darker as it accounts for the pixels underneath it as well. Multiplying more and more RGB values will eventually get you to just black.
```xml
<graphicData>
    <shaderType>PWBlendMultiply</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### Screen
> Looks at each channel’s color information and multiplies the inverse of the blend and base colors. The result color is always a lighter color. Screening with black leaves the color unchanged. Screening with white produces white. The effect is similar to projecting multiple photographic slides on top of each other.
* Any texture with this shader will function very similar to Linear Dodge, however, the whites won't be as intense or... blown out, but the colors will be slightly amplified in brightness.
```xml
<graphicData>
    <shaderType>PWBlendScreen</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### Subtract
> Looks at the color information in each channel and subtracts the blend color from the base color. In 8- and 16-bit images, any resulting negative values are clipped to zero.
* Any texture with this shader defined will be much darker than whatever color the texture originally was as the RGB values of each pixel in the background are subtracted by the RGB values of each pixel in the texture.
```xml
<graphicData>
    <shaderType>PWBlendSubtract</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### RGB To HSV
* This shader converts the texture's RGB channels to HSV (Hue, Saturation, Value) and then back to RGB as a final output for what you see on screen. This allows for much greater control of the texture's final color, the amount of gray in a particular color, and its overall brightness or color intensity.
   * > Hue is the color portion of the model, expressed as a number from 0 to 360°:
      > * Red falls between 0 and 60°, or 0 - 0.167 on a scale of 0 - 1.
      > * Yellow falls between 61 and 120°, or 0.169 - 0.333.
      > * Green falls between 121 and 180°, or 0.336 - 0.5.
      > * Cyan falls between 181 and 240°, or 0.502 -  0.666.
      > * Blue falls between 241 and 300°, or 0.669 to 0.833.
      > * Magenta falls between 301 and 360°, or 0.836 to 1.
   * > Saturation describes the amount of gray in a particular color, from 0 to 100 percent. Reducing this component toward zero introduces more gray and produces a faded effect. Sometimes, saturation appears as a range from 0 to 1, where 0 is gray, and 1 is a primary color.
   * > Value works in conjunction with saturation and describes the brightness or intensity of the color, from 0 to 100 percent, where 0 is completely black, and 100 (or 1 depending on the scale being used) is the brightest and reveals the most color.
* When applied to the vanilla `Bear_Grizzly` def via a [[PatchOperationAdd|https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations#PatchOperationAdd]], the below XML will give the bears' textures a 
```xml
<graphicData>
    <shaderType>PWBlendRGBToHSV</shaderType>
    <shaderParameters>
        <_H>0.85</_H>
        <_S>2.0</_S>
        <_V>1.0</_V>
    </shaderParameters>
</graphicData>
```

### Transparent RGB To Grayscale
* Similar to the Transparent RGB To Black shader above, this shader will desaturate every pixel in the texture leaving only the grayscale color values behind for each pixel while retaining all transparency.
```xml
<graphicData>
    <shaderType>PWBlendTransparentRGBToGrayscale</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```

### Transparent RGB To Black
* This turns the final color displayed for each pixel in our texture to pure black while still retaining full transparency values (alpha channel).
```xml
<graphicData>
    <shaderType>PWBlendTransparentRGBToBlack</shaderType>
    <!-- Extra data omitted for clarity. -->
</graphicData>
```