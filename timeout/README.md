# xmip-core-resilience-timeout

Timeout guard: an attempt that took longer than its limit is refused, even one that succeeded, unless the guard is lenient. A technology of [xmip-core-resilience](https://github.com/xmip-io/xmip-core-resilience).

## Verification

Run `cargo test --locked -p xmip-core-resilience-timeout` from the Xmip workspace.
