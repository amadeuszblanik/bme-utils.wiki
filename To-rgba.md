The `toRgba` function is used to convert a CSS color to RGBA format with a specified opacity. The function supports both hex and rgb color formats.

## Parameters

- `colour`: The color value to be converted to RGBA. This can be in the form of a hex code (`#ff0000`), an RGB/RGBA color (`rgb(255, 0, 0)` or `rgba(255, 0, 0, 0.5)`), or a named color (`red`, `blue`, etc.).
- `opacity`: The opacity value to be used for the RGBA format. This value should be between 0 and 1, with 1 being fully opaque and 0 being fully transparent.

## Return value

The `toRgba` function returns the RGBA representation of the input color, with the specified opacity.

## Example usage

```typescript
import { toRgba } from 'bme-utils';

console.log(toRgba('#ff0000', 0.5)); // Returns 'rgba(255,0,0,0.5)'

console.log(toRgba('rgb(0, 255, 0)', 0.8)); // Returns 'rgba(0,255,0,0.8)'

console.log(toRgba('blue', 0.3)); // Returns 'rgba(0,0,255,0.3)'
```

In the example above, the `toRgba` function is called with a hex code `#ff0000` and an opacity value of `0.5`, which returns the corresponding RGBA value `'rgba(255,0,0,0.5)'`. The function is also called with an RGB color `rgb(0, 255, 0)` and an opacity value of `0.8`, and a named color `blue` with an opacity value of `0.3`, which both return their corresponding RGBA values.