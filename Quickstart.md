# Quickstart

After installing the qualified Direct archive, save this example as `health.mjs` in your application
and run `node health.mjs`. The default API liveness check is anonymous.

```js
import { createVatClient } from "@vat-engine/sdk";

const { metadata } = await createVatClient().system.health();
console.log(metadata.status); // 200
```

Follow the setup guide before an authenticated read or write.

[Canonical SDK documentation](https://github.com/VAT-Engine/sdk-js/blob/main/MD/GUIDE.md)
