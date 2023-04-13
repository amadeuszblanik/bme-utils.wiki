The `maxIndex` function is used to get the last index of an array or string. If the array or string is empty, `null` is returned.

## Parameters

- `elements`: An array of elements or a string.

## Return value

The `maxIndex` function returns the last index of the array or string, or `null` if the array or string is empty.

## Example usage

```typescript
import { maxIndex } from 'bme-utils';

const list = [1, 2, 3];

console.log(maxIndex(list)); // Returns 2

const emptyList = [];

console.log(maxIndex(emptyList)); // Returns null

const str = 'Hello, world!';

console.log(maxIndex(str)); // Returns 11

const emptyStr = '';

console.log(maxIndex(emptyStr)); // Returns null
```

In the example above, the `maxIndex` function is called with an array of numbers `list`, which returns the last index of the array (`2`). The function is also called with an empty array `emptyList`, which returns `null`. The function is also called with a string `str`, which returns the last index of the string (`11`). The function is also called with an empty string `emptyStr`, which returns `null`.