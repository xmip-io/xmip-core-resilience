# xmip-core-resilience-circuit-breaker

Circuit breaker guard: consecutive failures open the circuit, attempts are refused while it is open, and one trial after the open period decides whether it closes. The open period is counted on the Clock it is handed (`xcore::Clock`). A technology of [xmip-core-resilience](https://github.com/xmip-io/xmip-core-resilience).

## Verification

Run `cargo test --locked -p xmip-core-resilience-circuit-breaker` from the Xmip workspace.
