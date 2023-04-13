The `randomElement` function is used to get a random element from an array. If the array is empty, `null` is returned.

## Parameters

- `elements`: An array of elements.

## Return value

The `randomElement` function returns a random element from the array, or `null` if the array is empty.

## Example usage

```typescript
import { randomElement } from 'bme-utils';

const list = [1, 2, 3];

console.log(randomElement(list)); // Returns a random element from the list

const emptyList = [];

console.log(randomElement(emptyList)); // Returns null
```

In the example above, the `randomElement` function is called with an array of numbers `list`, which returns a random element from the list. The function is also called with an empty array `emptyList`, which returns `null`.