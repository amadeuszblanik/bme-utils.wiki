The `detectDevice` function is used to determine the type of device (desktop, mobile, or tablet), the browser being used (Chrome, Firefox, Safari, Edge, IE, or unknown), and the operating system (iOS, Android, Windows, macOS, Linux, or unknown) based on the user agent string provided or the `navigator.userAgent` value.

## Parameters

- `userAgent` (optional): A string representing the user agent of the device. If not provided, the value of `navigator.userAgent` will be used instead.

## Return value

The `detectDevice` function returns an object with the following properties:
- `type`: The type of device detected (`desktop`, `mobile`, or `tablet`).
- `browser`: The browser being used (`Chrome`, `Firefox`, `Safari`, `Edge`, `IE`, or `unknown`).
- `os`: The operating system being used (`iOS`, `Android`, `Windows`, `macOS`, `Linux`, or `unknown`).

## Example usage

```typescript
import { detectDevice } from 'bme-utils';

const device = detectDevice();

console.log(device);
// Example output: { type: 'desktop', browser: 'Safari', os: 'macOS' }
```

In the example above, the `detectDevice` function is called with no parameters, which uses the `navigator.userAgent` value to determine the type of device, browser, and operating system being used. The result is logged to the console, which shows an example output of `{ type: 'desktop', browser: 'Safari', os: 'macOS' }`.