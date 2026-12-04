# xmip-core-resilience-timeout

Timeout guard: an attempt that took longer than its limit is refused, even one that succeeded, unless the guard is lenient. A technology of [xmip-core-resilience](https://github.com/xmip-io/xmip-core-resilience).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
