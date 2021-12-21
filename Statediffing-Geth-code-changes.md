This page describes the core changes to Geth to enable statediff subscriptions that we maintain in the [https://github.com/makerdao/go-ethereum/](https://github.com/makerdao/go-ethereum/) repository. Our changes are relatively minimal: a few hundred lines of code, plus tests and some configuration changes. These changes fall into the following categories:

- Changes to the state DB to return storage diffs.
- Changes to the blockchain to add a storage diff event feed.
- Changes that enable RPC subscriptions to the storage diff event feed.
- Cascading changes due to the modified state DB interface.
- Tests and configuration changes.

## State DB changes
The central change in our fork is a modification to [`core/state/statedb.go`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-c3757dc9e9d868f63bc84a0cc67159c1d5c22cc5d8c9468757098f0492e0658c) that returns an extra `StateChanges` value from calls to `statedb.Commit`. The state DB implementation is deep in the internals of Geth, and fortunately has not proven to change very frequently. The extra return value from `statedb.Commit` cascades to other calls to this method in other areas of the codebase, but in most cases the value can be ignored.

Files: 
- `core/state/statedb.go`: Calculate and return a `StateChanges` map from calls to [`Commit`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-c3757dc9e9d868f63bc84a0cc67159c1d5c22cc5d8c9468757098f0492e0658cR909).
- `core/state/stateobject.go`: Add a [`diffStorage`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-493fcc97ac5eefa37eef088731c482655afbae6c1ebaead72a88b7746897c606R85) attribute to the `StateObject` struct.
- `core/state/statedb_test.go`: Additional [tests](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-79d0959fe3c60993c127325cbb40c585d2f43a1e6fd04c95f63640425f7847e7R70) for our changes, plus [cascading changes](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-79d0959fe3c60993c127325cbb40c585d2f43a1e6fd04c95f63640425f7847e7R218) from the change to the `statedb.Commit` return values.

## Blockchain changes
We add an additional `event.Feed` called [`stateChangeEventFeed`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-53d5f4b8a536ec2a8c8c92bf70b8268f1d77ad77e9f316e6f68a2bcae5303215R182) in `core/blockchain.go`, similar to the existing `event.Feed` entries for logs and blocks. In addition, we add a `SubscribeStateChangeEvent` method to subscribe to state change events.

Files: 
- `core/blockchain.go`: Add [`stateChangeEventFeed`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-53d5f4b8a536ec2a8c8c92bf70b8268f1d77ad77e9f316e6f68a2bcae5303215R182)
- `core/blockchain.go`: Send [state changes to feed](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-53d5f4b8a536ec2a8c8c92bf70b8268f1d77ad77e9f316e6f68a2bcae5303215R1226) following `Commit`.
- `core/blockchain.go`: Add [`SubscribeStateChangeEvent`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-53d5f4b8a536ec2a8c8c92bf70b8268f1d77ad77e9f316e6f68a2bcae5303215R2197) function.
- `core/blockchain_test.go`: Add [tests](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-d78b498ba524953c810b53b2f1e866245d052a063863ed820c9b4852f8762d69R3109) for above changes.

## RPC subscription + filters
Adding an RPC subscription and filter query requires changing a number of files, but the pattern here is exactly the same implementation as filter queries for event logs: create a subscription, create a filter query, and expose these through the client interface.

Files:
- `core/events.go`: Add [`StateChangeEvent`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-076337bca6d03e3885b546968562e06052da99c26706640cff70ccc2c38afd23R40).
- `eth/api_backend.go`: Add [`SubscribeStateChangeEvent`](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-9886da3412b43831145f62cec6e895eb3613a175b945e5b026543b7463454603R238) to subscribe to state diff events. (Same pattern as log subscriptions).
- `internal/ethapi/backend.go`: Register state change subscription.
- `eth/filters/api.go`: Add [a filter](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-bbe984989be76dbc39ff9214d3a13800c4f876328ca26e98242db6e6774b3761R243) for state change subscriptions. Like logs, this accepts specific contract addresses to filter and maintains the same API as log filter queries.
- `eth/filters/filter.go`: Register the [statediff subscription](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-90b385ca21d56abfe607df82d6184bd887ebdfdecb1e9b94a758cb8e48cee17dR45).
- `eth/filters/filter_system.go`: Add state change payloads to [subscription struct](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-a7fcdf452bb761ffa685a92cb9bbd8d87291dc728f94b9067a5cf142cd8fe00bR83), add [handler](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-a7fcdf452bb761ffa685a92cb9bbd8d87291dc728f94b9067a5cf142cd8fe00bR402) for state change events. Update usage of subscription struct to include state change payloads.
- `eth/filters/filter_system_test.go`: Add [tests](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-bde64fca4d6ad48eee4fdae235e65dd4fb2b5b3df105cbf5d3b6ca80c2242181R740) for state change subscriptions.
- `eth/filters/statediff.go`: Add custom [statediff filter](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-0843cb7ab85e6ba43b457e2a9b8052cb97d95ebf39be2985d27b52bdf834500cR17).
- `ethclient/ethclient.go`: Expose statediff subscription in client interface.
- `light/lightchain.go`: Expose statediff subscription in client interface.
- `les/api_backend.go`: Expose statediff subscription in client interface.
- `accounts/abi/bind/backends/simulated.go`: Expose statediff subscription in client interface.

## Cascading changes:
The updated state DB `Commit` return value cascades to a few additional places in the codebase. In each of these, we ignore the additional arg. Here's [an example](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-8054548b94ddf864bb591112b8b43c764e2ca24fd3ff9ca360d40fb4f505c107R229).

Files:
- `cmd/evm/internal/t8ntool/execution.go`
- `core/chain_makers.go`
- `core/state/state_test.go`
- `core/state/sync_test.go`
- `eth/state_accessor.go`
- `tests/state_test_util.go`

## Configuration changes:
- Add a Docker compose and github workflow to smoke test diff subscriptions
- Remove builders from `.travis.yml` (We don't need to build official images and cannot push them to the geth Docker hub)
- Update a [config parameter](https://github.com/ethereum/go-ethereum/compare/release/1.10...makerdao:statediff-develop#diff-b7c935456d0abccb985c439d3c60f7c798d5eb2c81e3fc6ca07fc27df6c14b47R519) in `rpc/client_test.go`

 