The `firstElement` function is used to get the first element of an array. If the array is empty, `null` is returned.

## Parameters

- `list`: An array of elements.

## Return value

The `firstElement` function returns the first element of the array, or `null` if the array is empty.

## Example usage

```typescript
import { firstElement } from 'bme-utils';

const list = [1, 2, 3];

console.log(firstElement(list)); // Returns 1

const emptyList = [];

console.log(firstElement(emptyList)); // Returns null
```

In the example above, the `firstElement` function is called with an array of numbers `list`, which returns the first element of the array (`1`). The function is also called with an empty array `emptyList`, which returns `null`.