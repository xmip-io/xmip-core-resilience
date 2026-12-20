# xmip-core-resilience-rate-limit

Rate limit guard: a token bucket that refills one permit per interval up to a burst, and makes an attempt wait for its token rather than refusing it. The bucket refills on the Clock it is handed (`xcore::Clock`). A technology of [xmip-core-resilience](https://github.com/xmip-io/xmip-core-resilience).

## Verification

Run `cargo test --locked -p xmip-core-resilience-rate-limit` from the Xmip workspace.
