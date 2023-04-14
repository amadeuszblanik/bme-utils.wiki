The `blendColors` function is used to blend two RGB colors together based on a specified blending factor. The blending factor is a value between 0 and 1, with 0 representing the first color and 1 representing the second color. The function returns the blended RGB color as an object containing `r`, `g`, and `b` values.

## Parameters

- `rgbColour1`: An object containing the RGB values of the first color.
- `rgbColour2`: An object containing the RGB values of the second color.
- `factor` (optional): A numerical value between 0 and 1 representing the blending factor. Default value is 0.5.

## Return value

The `blendColors` function returns an object containing the blended RGB values `r`, `g`, and `b`.

## Example usage

```typescript
import blendColors from 'your-utils';

const color1 = { r: 255, g: 255, b: 255 };
const color2 = { r: 0, g: 0, b: 0 };
const factor = 0.25;

const blendedColor = blendColors(color1, color2, factor); // Returns { r: 191, g: 191, b: 191 }
```

In the example above, color1 is set to a white color (RGB: 255, 255, 255), color2 is set to a black color (RGB: 0, 0, 0), and factor is set to 0.25. The blendColors function is called with these parameters, which returns the blended color { r: 191, g: 191, b: 191 }.

## Errors

The blendColors function does not throw any errors. However, if the provided factor value is out of range (less than 0 or greater than 1), it will be clamped to the valid range (0-1).

