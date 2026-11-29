# Configuration

Set the intended server destination. For strict mode, enroll an independent trusted context binding before configuring a candidate key.

Set `maxResponseBytes` on `createVatClient()` or `createHttpTransport()`. The limit applies after
HTTP decompression, defaults to 16 MiB and accepts positive integer byte counts up to 128 MiB.
Use `signal`, `timeoutMs` and `deadlineMs` on individual calls.

[Canonical SDK documentation](https://github.com/VAT-Engine/sdk-js/blob/main/MD/GUIDE.md#establish-strict-context-protection)
