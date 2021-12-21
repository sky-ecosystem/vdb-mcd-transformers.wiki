This page describes common errors, common non-errors, and general troubleshooting.

# Common errors

## Failed deployment
Check Cloudwatch logs to see if the containers correctly started. Run the [diagnostic queries](https://github.com/makerdao/vdb-mcd-transformers/wiki/Diagnostic-queries) to check if the data layer is still syncing. (Header sync and extract diffs rarely change, so the usual culprit is a change made to the transformation layer containers).

## Missing data



## Query timeouts
Queries may time out in production, especially large summary queries like `getUrnsByIlk` and `allClips` for large collateral types like ETH-A. If a query times out, the GraphQL API will return a message like this:

```json
{
  "errors": [
    {
      "message": "canceling statement due to statement timeout",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "path": [
        "getUrnsByIlk"
      ]
    }
  ],
  "data": {
    "getUrnsByIlk": null
  },
  "meta": {
    "graphqlQueryCost": 158
  }
}
```

In most cases, these queries are already limited to a maximum page size, and the end user can tune this parameter. However, in some cases we may need to add or change the limit. You can tune page size using the Postgraphile [pagination cap parameters](https://www.graphile.org/postgraphile/production/#pagination-caps) (start here), or by adding a [max results](https://github.com/makerdao/vdb-mcd-transformers/blob/7b8f1e05042c922bc804a7667ce16ca738653438/db/schema.sql#L567) parameter to the underlying SQL function.

# Common non-errors

There are a few noisy log messages that cat can look concerning, but are not.

Unique constraint violations in log files (header sync, MCD execute). We occasionally receive duplicate headers due to re-orgs, which will log a message like this:

```json
{
    "blockNumber": 13849045,
    "headerHash": "0xa0d85d3fef24a4d0c6e7ed32752140da61bc43dbbbe8b070abc75c0f65b90fab",
    "headerId": 6721269,
    "level": "warning",
    "msg": "error marking header checked: pq: insert or update on table \"checked_headers\" violates foreign key constraint \"checked_headers_header_id_fkey\"",
    "time": "2021-12-21T14:28:48Z"
}
```

Connection errors in header sync. Occasionally header sync will fail to connect to RPC, but will retry. These are only an issue if the failed connection persists:

```
{
    "SubCommand": "headerSync",
    "level": "error",
    "msg": "headerSync: ValidateHeaders failed: error creating validation window: Post \"https://geth0.mainnet.makerops.services/rpc\": dial tcp 3.222.28.184:443: connect: connection refused",
    "time": "2021-12-21T11:34:25Z"
}
```

# General troubleshooting
- First, check if headers and diffs are correctly syncing using the [diagnostic queries](https://github.com/makerdao/vdb-mcd-transformers/wiki/Diagnostic-queries).
- Look in Sentry for application errors.
- Look at Cloudwatch logs for each container.
- Look at ECS logs for each service.