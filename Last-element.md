The `lastElement` function is used to get the last element of an array. If the array is empty, `null` is returned.

## Parameters

- `list`: An array of elements.

## Return value

The `lastElement` function returns the last element of the array, or `null` if the array is empty.

## Example usage

```typescript
import { lastElement } from 'bme-utils';

const list = [1, 2, 3];

console.log(lastElement(list)); // Returns 3

const emptyList = [];

console.log(lastElement(emptyList)); // Returns null
```

In the example above, the `lastElement` function is called with an array of numbers `list`, which returns the last element of the array (`3`). The function is also called with an empty array `emptyList`, which returns `null`.