# Direct SDK

Use the Direct client for deadlines, retries, context protection, pagination and verified export downloads.

Binary and CSV responses expose `kind: "bytes"` and `data: Uint8Array`. Pass the original
attachment to `prepareDownload()` to get the prepared download's `bytes`.

[Canonical SDK documentation](https://github.com/VAT-Engine/sdk-js/blob/main/README.md#context-protection-and-retries)
