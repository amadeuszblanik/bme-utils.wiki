The `randomBoolean` function is used to generate a random boolean value with a specified chance of being `true`. By default, the chance of being `true` is `0.5`.

## Parameters

- `trueChance` (optional): A number between `0` and `1` representing the chance of the boolean value being `true`. If not provided, the default value of `0.5` is used.

## Return value

The `randomBoolean` function returns a random boolean value with the specified chance of being `true`.

## Example usage

```javascript
import { randomBoolean } from 'bme-utils';

console.log(randomBoolean()); // Returns true or false randomly with a 50/50 chance

console.log(randomBoolean(0.8)); // Returns true with a 80% chance, or false with a 20% chance
```

In the example above, the `randomBoolean` function is called with no parameters, which generates a random boolean value with a 50/50 chance of being `true`. The function is also called with a `trueChance` parameter of `0.8`, which generates a random boolean value with an 80% chance of being `true`.