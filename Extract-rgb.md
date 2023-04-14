The `extractRgb` function is used to extract the RGB values from a given rgba or rgb color string. The function returns an object containing `r`, `g`, and `b` values if successful, or `null` if the input string is not a valid rgba or rgb color string.

## Parameters

- `rgba`: A string representing an rgba or rgb color (e.g., "rgba(255, 0, 0, 0.5)" or "rgb(255, 0, 0)").

## Return value

The `extractRgb` function returns an object containing the extracted RGB values `r`, `g`, and `b`, or `null` if the input string is not a valid rgba or rgb color string.

## Example usage

```typescript
import extractRgb from 'your-utils';

const rgbaString = 'rgba(255, 0, 0, 0.5)';
const rgbString = 'rgb(255, 0, 0)';

const extractedRgbFromRgba = extractRgb(rgbaString); // Returns { r: 255, g: 0, b: 0 }
const extractedRgbFromRgb = extractRgb(rgbString); // Returns { r: 255, g: 0, b: 0 }
```

In the example above, rgbaString is set to "rgba(255, 0, 0, 0.5)" and rgbString is set to "rgb(255, 0, 0)". The extractRgb function is called with these parameters, and in both cases, it returns the extracted RGB color { r: 255, g: 0, b: 0 }.

## Errors

The extractRgb function does not throw any errors. However, if the input string is not a valid rgba or rgb color string, it returns null.