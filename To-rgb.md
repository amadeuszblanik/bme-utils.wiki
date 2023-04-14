The `toRgb` function is used to convert a hexadecimal color string to its corresponding RGB values. The function takes a hexadecimal color string as input, handles shorthand notation (e.g., "#f00" instead of "#ff0000"), and returns an object containing `r`, `g`, and `b` values if successful, or `null` if the input string is not a valid hexadecimal color string.

## Parameters

- `hex`: A string representing a hexadecimal color (e.g., "#ff0000" or "#f00").

## Return value

The `toRgb` function returns an object containing the extracted RGB values `r`, `g`, and `b`, or `null` if the input string is not a valid hexadecimal color string.

## Example usage

```typescript
import toRgb from 'bme-utils';

const hexColor = "#ff0000";
const shortHexColor = "#f00";

const rgbFromHex = toRgb(hexColor); // Returns { r: 255, g: 0, b: 0 }
const rgbFromShortHex = toRgb(shortHexColor); // Returns { r: 255, g: 0, b: 0 }
```

In the example above, hexColor is set to "#ff0000" and shortHexColor is set to "#f00". The toRgb function is called with these parameters, and in both cases, it returns the extracted RGB color { r: 255, g: 0, b: 0 }.

## Errors

The toRgb function does not throw any errors. However, if the input string is not a valid hexadecimal color string, it returns null.