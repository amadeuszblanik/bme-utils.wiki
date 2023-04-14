The `toHex` function is used to convert RGB values to a hexadecimal color string. The function takes `r`, `g`, and `b` values as input, clamps them between 0 and 255, and returns the corresponding hexadecimal color string.

## Parameters

- `r`: The red component of the color, a number between 0 and 255.
- `g`: The green component of the color, a number between 0 and 255.
- `b`: The blue component of the color, a number between 0 and 255.

## Return value

The `toHex` function returns a string representing the hexadecimal color corresponding to the input RGB values.

## Example usage

```typescript
import toHex from 'your-utils';

const r = 255;
const g = 0;
const b = 0;

const hexColor = toHex(r, g, b); // Returns "#ff0000"
```

In the example above, r is set to 255, g is set to 0, and b is set to 0. The toHex function is called with these parameters, and it returns the hexadecimal color string "#ff0000".

## Errors

The toHex function does not throw any errors. However, if the input RGB values are out of range (less than 0 or greater than 255), they will be clamped to the valid range (0-255) using the clamp function.