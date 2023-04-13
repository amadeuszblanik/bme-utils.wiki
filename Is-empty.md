The `isEmpty` function is used to check if a value is empty. It returns `true` if the value is null, undefined, an empty array, an empty object, an empty string, or the number 0.

## Parameters

- `element`: A value of any type.

## Return value

The `isEmpty` function returns `true` if the value is null, undefined, an empty array, an empty object, an empty string, or the number 0. Otherwise, it returns `false`.

## Example usage

```typescript
import { isEmpty } from 'bme-utils';

console.log(isEmpty(null)); // Returns true
console.log(isEmpty(undefined)); // Returns true
console.log(isEmpty([])); // Returns true
console.log(isEmpty({})); // Returns true
console.log(isEmpty('')); // Returns true
console.log(isEmpty(0)); // Returns true

console.log(isEmpty([1, 2, 3])); // Returns false
console.log(isEmpty('Hello')); // Returns false
console.log(isEmpty(42)); // Returns false
```

In the example above, the `isEmpty` function is called with various values. The function returns `true` for null, undefined, an empty array, an empty object, an empty string, or the number 0. It returns `false` for an array with values, a non-empty string, and a non-zero number.