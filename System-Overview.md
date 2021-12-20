# System Overview

## Data dependencies

The core system has several data dependencies. In order to read on chain data, it requires access to several types of Ethereum nodes. In order to read/write raw and transformed data, it requires a Postgres database. Specific dependencies are:

1. A **Postgres database,** used by all three application layers to read/write data.
2. A **statediffing geth node,** used by the extract diffs process.
3. A standard Ethereum **full node**, used by the header sync and execute processes.
4. An **archive node**, used for storage backfills.

## Data synchronization layer

The synchronization layer is responsible for reading raw data and storing it untransformed in the database. Vulcanize syncs two types of raw data: block headers and storage diffs. 

### Header sync

The **header sync** process reads and stores raw block headers from an Ethereum node. This process validates headers from the last 15 blocks to detect reorgs and updates stored headers when they occur.

|-|-|
| --- | --- |
| Commands | `vulcanizedb headerSync` |
| Containers | `vdb-header-sync` |
| Dockerfile | [https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile](https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile) |
| DB tables | `public.headers` |
| Dependencies | A synced Ethereum node exposing a JSON-RPC interface. |

### Extract diffs

The **extract diffs** process reads and stores storage diffs from a statediffing Geth node. A "storage diff" represents a change in a storage value for a configured contract, and contains the storage key and updated storage value. This process uses a custom JSON-RPC subscription to receive statediff events, and must connect to a node running our [forked version](https://github.com/makerdao/go-ethereum) of Geth.

Like header sync, this process stores raw data, but does not transform the encoded storage values.

**Redundancy**

Reading historical storage diffs over a subscription as a node syncs and reading new incoming storage diffs from a fully synced node are both fast and performant, but backfilling diffs using `eth_getStorageAt` over JSON-RPC is extremely slow. For this reason, we run redundant statediffing Geth nodes and `vdb-extract-diffs` containers in production to reduce the likelihood of an outage.

In the event that both statediffing nodes or extract diffs processes fail, we would still be able to backfill data by syncing up a new node or running a large storage backfill, but it could take significant time and effort. 

| --- | --- |
| Commands | `vulcanizedb extractDiffs` |
| Containers | `vdb-extract-diffs` |
| Dockerfile | [https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile](https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile) |
| DB tables | `public.storage_diffs` |
| Dependencies | A synced Ethereum node running our custom statediffing Geth fork. |

## Data transformation layer

The data transformation layer is responsible for reading raw data from the data synchronization layer, transforming it into a format representing the core domain concepts of the Maker protocol, and storing it in higher level database schemas.

### Execute

The **execute** process runs any configured transformers. Transformers are [Go plugins](https://pkg.go.dev/plugin) that define how to read raw data from the database, convert it into a meaningful domain specific representation, and insert into higher level tables. Transformers must conform to a [specific interface](https://github.com/makerdao/vulcanizedb/blob/prod/documentation/custom-transformers.md), and the [vulcanizedb](https://github.com/makerdao/vulcanizedb) and [vdb-transformer-utilities](https://github.com/makerdao/vdb-transformer-utilities) packages provide framework code and helper utilities for creating new custom transformers.

In the context of Maker MCD, the `vdb-mcd-execute` container is configured with [over 150 transformers](https://github.com/makerdao/vdb-mcd-transformers/blob/prod/environments/mcdTransformers.toml), one for each event we track or contract whose storage values we watch. A separate `vdb-oasis-execute` container runs transformers for Oasis events.

**Plugin limitations**

Go plugins have some important limitations: they are only supported in UNIX environments, they must be built with the exact same dependencies present in the runtime environment, and upstream dependencies (like go-ethereum) are not always built and tested as plugins.  

| --- | --- |
| Commands | `vulcanizedb execute` |
| Containers | `vdb-mcd-execute`, `vdb-oasis-execute` |
| Dockerfile | [https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile](https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile) |
| DB tables | `maker.*` (e.g. `maker.clip_kick`, `maker.vat_ilk_art`, `maker.jug_drip`)
`oasis.*` (e.g. `oasis.log_bump`, `oasis.log_make`, `oasis.log_trade`) |
| Dependencies | A synced Ethereum node exposing a JSON-RPC interface (used to access event logs). A database populated with raw diffs and headers from the synchronization layer. |

### Backfill events

The **backfill events** process is a one time task that loads events for configured contracts for a range of past blocks. It requires access to a configuration file (`environments/backfillEvents.toml`) that describes contract addresses and events to backfill, and configured transformers to process log data. 

Backfilling events is typically fast, since the data can be efficiently read from event logs.

| --- | --- |
| Commands | `vulcanizedb backfillEvents` |
| Tasks | `vdb-backfill-events` |
| Dockerfile | [https://github.com/makerdao/vdb-mcd-transformers/blob/prod/dockerfiles/backfill_events/Dockerfile](https://github.com/makerdao/vdb-mcd-transformers/blob/prod/dockerfiles/backfill_events/Dockerfile) |
| DB tables | `maker.*` (e.g. `maker.clip_kick`, `maker.vat_ilk_art`, `maker.jug_drip`)
`oasis.*` (e.g. `oasis.log_bump`, `oasis.log_make`, `oasis.log_trade`) |
| Dependencies | A synced Ethereum node exposing a JSON-RPC interface (used to access event logs). A database populated with headers from the synchronization layer. |

### Backfill storage

The **backfill storage** process is a one time task that loads storage diffs for configured contracts for a range of past blocks. It requires access to a configuration file (`environments/backfillStorage.toml`) that describes contract addresses to backfill, and configured transformers to process storage diffs. 

Backfilling storage can be slow, since it relies on `eth_getStorageAt` over JSON-RPC. It is extremely slow for contracts with a large number of nested storage slots to scan, like the `Vat`, which contains mapping entries for each `Urn` and every `Dai` address.

| --- | --- |
| Commands | `vulcanizedb backfillStorage` |
| Tasks | `vdb-backfill-storage` |
| Dockerfile | [https://github.com/makerdao/vdb-mcd-transformers/blob/prod/dockerfiles/backfill_storage/Dockerfile](https://github.com/makerdao/vdb-mcd-transformers/blob/prod/dockerfiles/backfill_storage/Dockerfile) |
| DB tables | `public.storage_diffs`
`maker.*` (e.g. `maker.clip_kick`, `maker.vat_ilk_art`, `maker.jug_drip`)
`oasis.*` (e.g. `oasis.log_bump`, `oasis.log_make`, `oasis.log_trade`) |
| Dependencies | A synced Ethereum node running our custom statediffing Geth fork.  |

## API layer

The API layer is responsible for reading data from application specific schemas and presenting it over a GraphQL API.

### Postgraphile

We use [Postgraphile](https://www.graphile.org/postgraphile/) to expose tables from the underlying data transformation layer over a GraphQL API. Postgraphile is a Nodejs library and API server that reads our Postgres database schema and automatically generates a GraphQL API. 

This means that the GraphQL representation of stored data is closely coupled to the schema design of the underlying database. In most cases, this is what we want: the API is meant to expose protocol data directly. However, we make use of [computed columns](https://www.graphile.org/postgraphile/computed-columns/) and [custom queries](https://www.graphile.org/postgraphile/custom-queries/) in a few places to improve usability of the API. 

For example, the time series data used by [MKR Analytics](https://www.mkranalytics.com/) comes from a custom query. So does the high level auction and vault data returned by `allClips` and `getUrnsByIlk`. We typically define these in cases where we need to combine or aggregate data from multiple tables.  Computed columns and custom queries are defined as Postgres functions in the `api.*` schema. 

**Working with Postgraphile**

Working with Postgraphile can feel a little unusual, since there is no application layer between the API and the database. Instead, the application layer is the `api.*` schema in Postgres. Customizing this layer means writing Postgres functions and database migrations rather than application code.

| --- | --- |
| Commands | `yarn start` |
| Containers | `vdb-postgraphile` |
| Dockerfile | [https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile](https://github.com/makerdao/vulcanizedb/blob/prod/dockerfiles/header_sync/Dockerfile) |
| DB tables | `maker.*`, `oasis.*`,
`api.*` (e.g. `api.sin_act`, `api.time_ilk_snapshot`, `api.all_clips`) |
| Dependencies | A database populated with transformed data from the data transformation layer. |