The `debounce` function is used to limit the frequency of a function being called. It delays the execution of the function until after a specified amount of time has elapsed since the last time it was called. If the function is called again before the specified time has elapsed, the timer is reset.

## Parameters

- `callback`: The function to debounce.
- `wait`: The amount of time in milliseconds to wait before executing the debounced function. Defaults to `450` milliseconds.

## Return value

The `debounce` function returns a new function that can be called in place of the original function. This new function will execute the original function after a delay of `wait` milliseconds has elapsed since the last time it was called.

## Example usage

```typescript
import { debounce } from 'bme-utils';

const handleClick = () => {
  console.log('Clicked!');
};

const debouncedClick = debounce(handleClick);

// The handleClick function will only be called once, 450ms after the last time debouncedClick is called.
debouncedClick();
debouncedClick();
debouncedClick();
```

In the example above, the `debounce` function is used to create a new function `debouncedClick` from the original function `handleClick`. The `debouncedClick` function is called three times in quick succession, but the `handleClick` function will only be executed once, 450 milliseconds after the last time `debouncedClick` was called.