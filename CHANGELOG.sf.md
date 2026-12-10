## v3.13.0-fh3.0

* Bumped to [3.13.0](https://github.com/OffchainLabs/nitro/releases/tag/v3.13.0).
    * Several configuration flags were removed: `--node.message-extraction.*`, `execution.expose-multi-gas`, `blocks-reexecutor.validate-multigas`, `execution.caching.state-size-tracking` and `node.batch-poster.use-access-lists`. Delete them from config files before upgrading.
    * `--chain` no longer accepts a legacy Arbitrum genesis. Use chain-info or `--genesis`.
    * Receipts no longer have the `multiGasUsed` field. It was never part of the Firehose block.
* Updated `go-ethereum` to [e4b75aeb78](https://github.com/streamingfast/go-ethereum/commit/e4b75aeb788d1ddaa0709c8d8dd48cc3cdc13c68), which brings the go-ethereum revision pinned by nitro v3.13.0 (upstream geth v1.17.7). The Firehose output of blocks up to ArbOS 61 does not change.
* Added ArbOS 70 (Amsterdam). No chain has scheduled it, but this release applies it if one does. From the upgrade block on:
    * Every non-zero ETH transfer made by the EVM adds a `Transfer` log from `0xff…fe` (EIP-7708) to the call that moves the value, which shifts the receipt log indexes. Deposits and ArbOS transfers (fees, escrow, retryable refunds) add no log.
    * A `SELFDESTRUCT` to itself keeps the balance, so its burn balance change is gone (EIP-8246).
    * The upgrade block's internal transaction deploys the deterministic CREATE2 factory (EIP-7997), and Stylus calls are priced by argument count.
* An ArbOS upgrade to a version from 62 to 69 is now accepted as a no-op instead of stopping the node.

## v3.12.4-fh3.0

* Bumped to [3.12.4](https://github.com/OffchainLabs/nitro/releases/tag/v3.12.4).
    * Also contains [3.12.3](https://github.com/OffchainLabs/nitro/blob/v3.12.4/CHANGELOG.md), which has no GitHub release.
* Updated `go-ethereum` to [fec47e1024](https://github.com/streamingfast/go-ethereum/commit/fec47e10248fe892fc98e8905ffddb76b4eb1297), which brings the go-ethereum revision pinned by nitro v3.12.4 (JSON-RPC decoding, database close and JS tracer fixes, no Firehose change).

## v3.12.2-fh3.0

* Bumped to [3.12.2](https://github.com/OffchainLabs/nitro/releases/tag/v3.12.2).
* Updated `go-ethereum` to [1927c192f0](https://github.com/streamingfast/go-ethereum/commit/1927c192f0fa59a6584fe65d9fe2b0675275b201), which brings the go-ethereum revision pinned by nitro v3.12.2 (freezer fixes only, no Firehose change).

## v3.12.1-fh3.0

* Bumped to [3.12.1](https://github.com/OffchainLabs/nitro/releases/tag/v3.12.1).
    * Also contains [3.12.0](https://github.com/OffchainLabs/nitro/releases/tag/v3.12.0) and [3.11.5](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.5).
* Updated `go-ethereum` to [d3459f8e99](https://github.com/streamingfast/go-ethereum/commit/d3459f8e990246d4ebf7b4c7eb1d4dc1b8f609c5), which brings the go-ethereum revision pinned by nitro v3.12.1 (upstream geth v1.17.4).
    * A contract destroyed by `SELFDESTRUCT` now has its nonce reset to 0 and its code removed in the trace, both recorded on the root call after it ends, like on Ethereum. A `SELFDESTRUCT` to itself records a single withdraw balance change instead of a withdraw, refund and withdraw.
* Updated `go-ethereum` to [3e482863c3](https://github.com/streamingfast/go-ethereum/commit/3e482863c3a5cd527735c9f745852a94e9b52f7f), which moves Firehose tracing to the shared [evm-firehose-tracer-go](https://github.com/streamingfast/evm-firehose-tracer-go) library. The output changes from the switch block onward:
    * Blocks are now `ver: 5`, the Firehose 2.3 backward compatibility mode is gone. `accountCreations` is no longer recorded, `executedCode` is true when an opcode ran, CREATE calls keep their input, the transaction `returnData` is set, root calls keep their begin ordinal, and selfdestruct balance changes are no longer reordered or duplicated.
    * Gas changes and no-op state changes (old value equal to new value) are no longer recorded.
    * Receipt log `index` counts the logs of reverted calls, like on other chains.
    * `addressDelegatesTo` (EIP-7702) is now set from ArbOS 40.
    * The LIB advertised on each block never trails it by more than 200 blocks.
    * The output uses Firehose protocol 3.1 (`FIRE INIT 3.1`), read by `firehose-ethereum` v2.14.4 and later.
    * A failed write to the Firehose output now stops the node instead of dropping the block.
* Blocks up to ArbOS 40 are now traced like newer ones: ArbOS execution of deposit, internal and submit-retryable transactions, the auto-redeem call and transfers made outside the EVM are reported to live tracers again, as in upstream nitro. This only changes the output when reprocessing blocks up to ArbOS 40.

## v3.11.4-fh3.0

* Bumped to [3.11.4](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.4).
    * Also contains [3.11.3](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.3).
* Updated `go-ethereum` to [95b0642399](https://github.com/streamingfast/go-ethereum/commit/95b0642399c3a06e6e49e19684811fdf72c64e7a), which brings the go-ethereum revision pinned by nitro v3.11.4.
    * Keccak preimages are now kept only when they explain a storage slot changed in the block, including slots of mappings nested in structs or array elements (up to 16 levels deep). All other preimages are dropped before the block is encoded.

## v3.11.2-fh3.0-5

* Changed the Docker image to use `firehose-ethereum:latest` instead of a pinned version. At release time it contains [v2.23.0](https://github.com/streamingfast/firehose-ethereum/releases/tag/v2.23.0).

## v3.11.2-fh3.0-4

* Updated `go-ethereum` to [5c4f5d2aba](https://github.com/streamingfast/go-ethereum/commit/5c4f5d2aba58a7513fbf095fe534d06958fe8c3d).
    * Stopped recording keccak preimages larger than 256 bytes on calls. The map exists so a consumer can walk a storage slot back to the mapping key or array that produced it, and Solidity's slot derivations are small: 32 bytes for a dynamic array or a long `bytes`/`string`, 64 bytes for a mapping with a value-type key, and 32 bytes plus the key for a `mapping(string => V)`. 256 bytes covers all of those, with room for a 224-byte dynamic key. The large ones came from contracts hashing their own data and could reach 64 KiB each; they are dropped rather than truncated, since a truncated preimage no longer hashes back to its key.
    * Added a regression test asserting that the arbitrum-simulated transaction types (deposit, submit-retryable, internal) keep their two-call shape: an empty simulated root plus the nested ArbOS execution frame.

## v3.11.2-fh3.0-3

* Pinned `firehose-ethereum` to [v2.21.0](https://github.com/streamingfast/firehose-ethereum/releases/tag/v2.21.0), which brings the `--common-merged-blocks-bundle-size` flag.
* Fixed the Docker build failing with `forge: No such file or directory`: the Foundry installer no longer adds its bin directory to `~/.bashrc`, so the `contracts-builder` stage now sets `PATH` itself.
* Fixed the release job failing to extract release notes: the changelog section is now selected by version instead of taking whichever section comes first.
* Added `linux/arm64` support: the published Docker image is now a multi-arch manifest covering `linux/amd64` and `linux/arm64`, and releases ship a `nitro_linux_arm64` binary alongside `nitro_linux_amd64`.
* Changed the Firehose Ethereum base image to be pinned by digest for the whole build, so both architectures in a manifest are guaranteed to embed the same `firehose-ethereum` build.
* Removed the `<version>-fireeth-<fireeth version>` image tag. Releases are identified by their version alone, e.g. `v3.11.2-fh3.0`.
* Fixed the bare commit-sha image tag being published by both the branch run and the tag run when a tag is pushed on a `release/*` branch head, where whichever finished last silently won. Only branch builds publish it now.

## v3.11.2-fh3.0

* Bumped to [3.11.2](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.2).
    * Also contains [3.11.1](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.1).
* `go-ethereum` unchanged at [arbitrum-v3.11.1-fh-2](https://github.com/streamingfast/go-ethereum/tree/arbitrum-v3.11.1-fh-2): upstream nitro keeps the same go-ethereum revision between v3.11.1 and v3.11.2, and no firehose change is required.

## v3.11.0-fh3.0

* Bumped to [3.11.0](https://github.com/OffchainLabs/nitro/releases/tag/v3.11.0).
    * Also contains [3.10.0](https://github.com/OffchainLabs/nitro/releases/tag/v3.10.0) and [3.10.1](https://github.com/OffchainLabs/nitro/releases/tag/v3.10.1).
* Updated `go-ethereum` to [arbitrum-v3.11.0-fh-1](https://github.com/streamingfast/go-ethereum/tree/arbitrum-v3.11.0-fh-1).

## v3.9.3-fh3.0

* Bumped to [3.9.3](https://github.com/OffchainLabs/nitro/releases/tag/v3.9.3).

## v3.9.1-fh3.0

* Bumped to [3.9.1](https://github.com/OffchainLabs/nitro/releases/tag/v3.9.1).

## v3.8.0-fh3.0

* Bumped to [3.8.0](https://github.com/OffchainLabs/nitro/releases/tag/v3.8.0).

## v3.7.6-fh3.0

* Bumped to [3.7.6](https://github.com/OffchainLabs/nitro/releases/tag/v3.7.6).
    * Also contains [3.7.5](https://github.com/OffchainLabs/nitro/releases/tag/v3.7.5).

## v3.7.4-fh3.0

* Bumped to [3.7.4](https://github.com/OffchainLabs/nitro/releases/tag/v3.7.4) leveraging native live tracer now built in in `nitro` codebase directly.

## v3.7.3-fh3.0-5

* This is a re-release of 3.7.3 with build and release notes fixes

### v3.7.3

* Bumped to [3.7.3](https://github.com/OffchainLabs/nitro/releases/tag/v3.7.3).