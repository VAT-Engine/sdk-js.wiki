# Authentication

Choose the least required API-key scope, keep secrets server-side and use the explicit registration and claim workflow when applicable.

Strict context protection supplies `X-VAT-Expected-Context` automatically for protected
requests. Leave that header out of call options in strict mode.

[Canonical SDK documentation](https://github.com/VAT-Engine/sdk-js/blob/main/MD/GUIDE.md#choose-a-deployment-and-credential)
