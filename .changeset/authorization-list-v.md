---
"viem": patch
---

Fixed `formatTransactionRequest`, and actions that use it such as `call`, `createAccessList`, `estimateGas`, `fillTransaction`, `sendTransaction`, `sendTransactionSync`, `signTransaction`, and `simulateBlocks`, sending `v` instead of `yParity` for an authorization that has only `v`, and rejected a `v` that has no `yParity`.
