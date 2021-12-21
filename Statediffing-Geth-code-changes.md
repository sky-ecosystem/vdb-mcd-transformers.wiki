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

 