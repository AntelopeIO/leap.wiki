# Leap 5.0 Upgrade Guide

## Deprecations
Deferred Transactions were previously deprecated and have been removed. No new deferred transactions may be created. Existing deferred transactions, will be blocked from executing.

## Restart from Snapshot Required
Leap 5.0 must be restarted from a snapshot, or recovered from a full transaction sync due to structural changes to the state memory storage. The format for Snapshots remains unchanged (v6).

Below are example steps for restarting from snapshot on ubuntu:
- Download Latest Release
   - Head to the [Leap Releases](https://github.com/AntelopeIO/leap/releases) to download the latest version
- Create a New Snapshot 
   - `curl -X POST http://127.0.0.1:8888/v1/producer/create_snapshot`
- Remove old package
   - `sudo apt-get remove -y leap`
- Install new package 
   - `apt-get install -y ./leap[-_][0-9]*.deb` 

## Required Configuration Changes
The following changes to configuration are required for nodes running Leap 5+ to function correctly.

### Confirm `max-nonprivileged-inline-action-size` is not set
As of Leap v5.0.0-rc1, node operators MUST ensure the `max-nonprivileged-inline-action-size` parameter is not set in config.ini to allow nodeos to start.

## Recommended Configuration Changes
The following changes to configuration are recommended for nodes running Leap 5+

### Modify Transaction Time Windows
- Remove `max-transaction-time`
- Set `max-transaction-time1` to 151 (151ms)
- Set `read-only-read-window-time-us` to 165,000 (165ms)

These updates are based on performance testing along with empirical data. In production environments, we have noticed cases of transactions exceeding the 30ms limit, and we recommend increasing the time window. `max-transaction-time` should be removed to allow enforcement of the transaction wall-clock deadline to be driven by the objective on-chain limit.

All read actions are performed in parrellel. For example`get_table_rows` rpc is run in parrallel inside the read window. For this reason the read-only time window needs to be bigger. Transactions are either read only or not read only. Transactions do not have read-only components.

> Note:the read-only configuration changs apply only to Leap Versions 4.x and later.

## New & Modified Options
### New commmand line options
- `sync-peer-limit` can limit the number of peers to sync from. The Default value is 3.
- `eos-vm-oc-enable` has a new mode `auto` which automatically uses OC when building blocks, applying blocks, executing transactions from HTTP or P2P, and executing contracts on eosio.* accounts (eosio, eosio.token, eosio.ibc, and eosio.evm). `eos-vm-oc-enable=auto` is the new default.

### New config options
- `http-category-address` can be used to configure all addresses in command line and ini file. The option can be used multiple times as needed.

### Modified option behavior
- Specify `--p2p-listen-endpoint` and `--p2p-server-address` multiple times
- `sync-fetch-span` default changed from 100 to 1000
- `disable-replay-opts` is automatically set to true if state history plugin is enabled. This option may be specified in a configuration file
- `read-only-transaction-threads` can now be set to a max of 128
- `abi-serializer-max-time-ms` has been updated to limit time spent serializaing object on the main thread, and deserializing single objects on the HTTP threads. 
- The default value of `http-max-response-time-ms` has been changed from 30ms to 15ms