Below are all the new shader properties added by Pixel Wizardry to allow more refined control over the shader's behavior in XML. Specifically within the <shaderParameters> node in any ThingDef's <graphicData> node.

***

### _PulseSpeed
* Controls the speed or pace at which the effects of the specified shader oscillate. (Pulse shaders)
### _PulseAmplitude
* Controls the intensity at which the effects of the specified shader oscillate. (Pulse shaders)
### _OscillationSpeed
* Controls the speed or pace at which the effects of the specified shader oscillate. (Non-pulse shaders)
### _HueLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Hue.
### _SaturationLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Saturation.
* (0.0 = grayscale, 1.0 full color)
### _ValueLerp
* Controls the min and max bounding values to lerp between for the HSVToRGB shader's Value.
* (0.0 = black, 1.0 = full color)