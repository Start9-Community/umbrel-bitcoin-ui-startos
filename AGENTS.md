# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **`ssl: false` on the RPC lookup only.** Bitcoin binds RPC as `protocol: 'http'`, which publishes both a plaintext and a TLS address; the ZMQ bindings publish a single plaintext leg each, where passing `ssl` selects nothing.
- **`.startos` DNS is deprecated — never reintroduce it.** Host ids and internal ports come from `bitcoin-core-startos/startos/utils`, not literals.
- **Omit an env var when its address is null.** The `.const()`s heal the UI with one restart on Bitcoin install/uninstall and cause none on a Bitcoin update; a fabricated address would defeat both.
