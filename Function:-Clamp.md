The `clamp` function is used to constrain a given numerical value between a specified minimum and maximum value. If the given value is less than the minimum, the function returns the minimum value. If the given value is greater than the maximum, the function returns the maximum value. Otherwise, the function returns the original value.

## Parameters

- `value`: A numerical value that needs to be constrained.
- `min`: The minimum value that `value` can be.
- `max`: The maximum value that `value` can be.

## Return value

The `clamp` function returns a numerical value that is guaranteed to be between `min` and `max`.

## Example usage

```typescript
import { clamp } from 'bme-utils';

const value = 10;
const min = 0;
const max = 5;

const constrainedValue = clamp(value, min, max); // Returns 5
```

In the example above, `value` is set to `10`, `min` is set to `0`, and `max` is set to `5`. The `clamp` function is called with these parameters, which returns `5` since `10` is greater than `max`.

## Errors

If `min` is greater than `max`, the `clamp` function throws an error with the message `"bme-utils/clamp:: minimum value can't be higher than maximum."`.