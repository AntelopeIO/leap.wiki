For deprecations prior to the release of Leap 3.1 please see https://github.com/EOSIO/eos/issues/7597.

## Significant notable deprecations in Leap software

<!--
😺 oh hai! empty row you can copy pasta for spacing if needed
| | -| - | - | - | - |
-->
| Feature| Date of Deprecation Notice | Deprecation Announcement Link | Date of Removal | Removal Version | Alternative to Consider |
| --- | :---: | :---: | :---: | :---: | :---: |
| count field in `get_table_by_scope` response | 2024/01/17 | [Issue #2091 - Count field in `get_table_by_scope` response - Deprecate in v6 and remove in v7](https://github.com/AntelopeIO/leap/issues/2091) | - | v7.0.0 |  |
| history_plugin | 2018-08-14 | [v1.2.0](https://github.com/EOSIO/eos/releases/tag/v1.2.0) | 2022-08-23 | Leap v3.1.0 |                      state_history_plugin, trace_api_plugin |
| mongo_db_plugin | 2019-04-29 | [v1.8.0-rc1](https://github.com/EOSIO/eos/releases/tag/v1.8.0-rc1) | 2022-08-23 | Leap v3.1.0 |             state_history_plugin, trace_api_plugin |
| wabt | 2019-04-29 | - | 2022-01-31 | Mandel v3.0.0 | EOS VM (default in 3.0+) |
| macOS support | -| - | 2022-01-31 | Mandel v3.0.0 | None<br>Native macOS support now best-effort |
| cleos wast output | - | - | 2022-06-15 | Mandel v3.1.0 | Use external tooling (wabt etc) |
| `/v1/chain/abi_bin_to_json`, `/v1/chain/abi_json_to_bin` | 2022-06-15 | [v3.1.0-rc1](https://github.com/eosnetworkfoundation/mandel/releases/tag/v3.1.0-rc1) | 2023-04-23 | v4.0.0 | Use [wharfkit](https://wharfkit.com/) or other client side conversion |
| `/v1/chain/send_transaction`, `/v1/chain/push_transaction`, `/v1/chain/push_transactions` | 2023-04-11 | [v4.0.0-rc3](https://github.com/eosnetworkfoundation/mandel/releases/tag/v3.1.0-rc1) | - | TBA | Use `send_transaction2` |
| Direct YubiHSM support | pre-3.1.0 | [issue 110](https://github.com/eosnetworkfoundation/mandel/issues/110) | - | v4.0.0 | none at   current time;<br>could continue to use old keosd with feature |
| `private-key` nodeos config | pre-1.0.0 | [notice present in 1.0.0 nodeos](https://github.com/EOSIO/eos/blob/v1.0.0/plugins/producer_plugin/producer_plugin.cpp#L422) | - | TBA | `signature-provider` nodeos config |
| HTTPS in nodeos and keosd | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | v4.0.0 | Reverse proxy |
| Speculative mode | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | v4.0.0 | Head mode |
| blocklog-util | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | TBA | leap-util |
| trx_test_gen_plugin | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | TBA | TBA |
| login_plugin | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | TBA | none |
| fc repo | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | TBA | none |
| wasm-spec-tests repo | 2022/10/07 | [v3.2.0-rc1](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0-rc1) | - | TBA | none |
| eosio-launcher | 2023/01/05 | [v3.2.0](https://github.com/AntelopeIO/leap/releases/tag/v3.2.0) | - | TBA | none |
| cleos send transaction --read-only | 2022/11/17 | [PR 483](https://github.com/AntelopeIO/leap/pull/483) | - | TBA | --dry-run |
| Ubuntu 18.04 support | TBA | TBA in 4.0.0 | - | TBA | Use Ubuntu 20.04+ |
| disable-subjective-billing | 2023/05/24 | [PR 1209](https://github.com/AntelopeIO/leap/pull/1209) | - | v5.0.0 | set `disable-subjective-p2p-billing = true` and `disable-subjective-api-billing = true` |

## Significant notable proposed deprecations

These proposed deprecations are seeking feedback from users
* [Require producer authority ("BP key") to be a single K1 key for each producer](https://github.com/eosnetworkfoundation/mandel/issues/183)