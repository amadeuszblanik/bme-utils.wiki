The `toRgba` function is used to convert a color string (either in hexadecimal, rgba, or rgb format) to an rgba color string with a specified opacity. The function takes a color string and an opacity value as input and returns the corresponding rgba color string.

## Parameters

- `colour`: A string representing a color (e.g., "#ff0000", "rgba(255, 0, 0, 0.5)", or "rgb(255, 0, 0)").
- `opacity`: A number between 0 and 1 representing the desired opacity of the resulting rgba color string.

## Return value

The `toRgba` function returns a string representing the rgba color corresponding to the input color string and opacity value.

## Example usage

```typescript
import toRgba from 'bme-utils';

const hexColor = "#ff0000";
const rgbaColor = "rgba(255, 0, 0, 0.5)";
const opacity = 0.8;

const rgbaFromHex = toRgba(hexColor, opacity); // Returns "rgba(255,0,0,0.8)"
const rgbaFromRgba = toRgba(rgbaColor, opacity); // Returns "rgba(255,0,0,0.8)"
```

In the example above, hexColor is set to "#ff0000", rgbaColor is set to "rgba(255, 0, 0, 0.5)", and opacity is set to 0.8. The toRgba function is called with these parameters, and in both cases, it returns the rgba color string "rgba(255,0,0,0.8)".

## Errors

The toRgba function throws an error with the message "Missing rgb value from '<colour>'" if the input color string is not a valid hexadecimal, rgba, or rgb color string.

## Notes

The toRgba function internally uses the toRgb function to convert hexadecimal color strings to RGB values, and the extractRgb function to extract RGB values from rgba or rgb color strings.
```