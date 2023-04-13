The `randomNumber` function is used to generate a random integer between a minimum and maximum value. By default, the minimum value is `1`.

## Parameters

- `max`: The maximum integer value that can be generated.
- `min` (optional): The minimum integer value that can be generated. If not provided, the default value of `1` is used.

## Return value

The `randomNumber` function returns a random integer between the minimum and maximum value.

## Example usage

```typescript
import { randomNumber } from 'bme-utils';

console.log(randomNumber(10)); // Returns a random integer between 1 and 10

console.log(randomNumber(100, 50)); // Returns a random integer between 50 and 100
```

In the example above, the `randomNumber` function is called with a maximum value of `10`, which generates a random integer between `1` and `10`. The function is also called with a minimum value of `50` and a maximum value of `100`, which generates a random integer between `50` and `100`.