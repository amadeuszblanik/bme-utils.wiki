The `compareObject` function is used to compare two objects by converting them into strings using `JSON.stringify()` and comparing the resulting strings.

## Parameters

- `objectA`: The first object to compare.
- `objectB`: The second object to compare.

## Return value

The `objectsAreEqual` function returns `true` if `objectA` and `objectB` are equal in terms of their key-value pairs and order, and `false` otherwise.

## Example usage

```typescript
import { compareObjects } from 'bme-utils';

const objectA = { a: 1, b: 2 };
const objectB = { b: 2, a: 1 };
const objectC = { a: 1, b: 3 };

console.log(compareObjects(objectA, objectB)); // Returns true
console.log(compareObjects(objectA, objectC)); // Returns false
```

In the example above, `objectA` and `objectB` have the same key-value pairs but in a different order. The `compareObjects` function is called with these objects as parameters, which returns `true` since `JSON.stringify(objectA)` and `JSON.stringify(objectB)` are the same. The function is also called with `objectA` and `objectC` as parameters, which returns `false` since `objectC` has a different value for the `b` key.