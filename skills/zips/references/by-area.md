Rendered from by-area.tsv by scripts/index.py, with the statuses of the index and the heights of deployments.md. Do not edit.

## Compact blocks and the light-client protocol

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 307 | Light Client Protocol for Payment Detection |  | Draft |  | zcash_client_backend::{proto, scanning}; lightwallet-protocol walletrpc/compact_formats.proto | deployed through software, not an upgrade: the protocol every light wallet speaks today |
| 225 | Version 5 Transaction Format |  | Final |  | zcash_primitives::transaction | v5 transaction format |
| 229 | Version 6 Transaction Format |  | Final | NU6.3 activates on mainnet at 3428143 | zcash_primitives::transaction | the v6 format NU6.3 introduced |
| 244 | Transaction Identifier Non-Malleability |  | Final |  | zcash_primitives::transaction::txid | txid and auth digests; v6 extends the digest tree |
| 224 | Orchard Shielded Protocol |  | Final |  | zcash_client_backend::proto (CompactOrchardAction conversions); lightwallet-protocol walletrpc/compact_formats.proto | Orchard actions in compact form |
| 258 | Deployment of the NU6.3 Network Upgrade |  | Final | NU6.3 activates on mainnet at 3428143 | zcash_protocol::consensus | the NU6.3 deployment ZIP |
| 2005 | Ironwood Quantum Recoverability |  | Final | NU6.3 activates on mainnet at 3428143 | zcash_client_backend::scanning (scanning/compact.rs) | Ironwood pool; recoverable notes carry lead byte 0x03 |
| 221 | FlyClient - Consensus-Layer Changes |  | Final |  | zcash_history; zebra-chain history_tree.rs, primitives/zcash_history.rs, block/commitment.rs | FlyClient commitments in the block header |
| 209 | Prohibit Out-of-Range Chain Value Pool Balances |  | Final |  | zebra-chain value_balance.rs | chain value pool balances |

## Transaction parsing and txids

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 225 | Version 5 Transaction Format |  | Final |  | zcash_primitives::transaction | v5 format |
| 229 | Version 6 Transaction Format |  | Final | NU6.3 activates on mainnet at 3428143 | zcash_primitives::transaction | v6, ungated in the crate |
| 244 | Transaction Identifier Non-Malleability |  | Final |  | zcash_primitives::transaction::txid | non-malleable txids; the crate computes the v6 extension |
| 2003 | Disallow version 4 transactions |  | Final | NU7 activates on mainnet at 3543405 | zcash_primitives::transaction | the version number MUST be 5 or 6 from NU7 onward |

## Fees, input selection, dust

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 317 | Proportional Transfer Fee Mechanism | R0 | Active |  | zcash_primitives::transaction::fees::zip317; zcash_client_backend::fees::zip317 | the fee mechanism before NU6.3; marginal fee 5000 |
| 317 | Proportional Transfer Fee Mechanism | R1 | Active | NU6.3 activates on mainnet at 3428143 | zcash_client_backend::fees | adds Ironwood-pool actions to logical_actions |
| 317 | Proportional Transfer Fee Mechanism | R2 | Proposed |  | zcash_primitives::transaction::fees::zip317 (marginal_fee) | the ZIP 2009 change: marginal_fee goes from 5000 to 1000 and weight_ratio_cap from 4 to 10, from mainnet 3590000 and testnet 4465026; the height that counts is the one the transaction is expected to be mined at for a wallet, the next block's for a node |
| 317 | Proportional Transfer Fee Mechanism | R3 | Draft | Draft, and NU8 activates on mainnet at 3685000 | zcash_primitives::transaction::fees::zip317 | one logical action per 160 legacy or 800 post-quantum transparent input bytes, for every transaction version |
| 2009 | Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10 |  | Active |  | zcash_primitives::transaction::fees::zip317 | wallets SHOULD adopt marginal_fee 1000 at mainnet 3590000; zip317::marginal_fee(params, target_height) returns 5000 before that height and 1000 from it, and the MARGINAL_FEE constant is deprecated |
| 315 | Best Practices for Wallet Implementations |  | Draft |  | zcash_client_backend::data_api::wallet::input_selection (SpendPolicy, GreedyInputSelector) | "Information leakage for transfers between pools": wallets MUST NOT automatically combine funds across pools to satisfy a transfer. librustzcash main (3c76c2d822, 2026-10-09) leaves it to the caller: the default SpendPolicy permits every pool and the selector may combine them; restrict SpendPolicy to one pool, or use DustAction::AddDustToFee, to stay in one pool |

## Pool migration

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 318 | Orchard to Ironwood Migration |  | Draft | Draft, and NU6.3 activates on mainnet at 3428143 | zcash_pool_migration; zcash_protocol::zip318 | Orchard to Ironwood migration, not a payments ZIP |

## Addresses, keys, viewing keys

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 316 | Unified Addresses and Unified Viewing Keys | R0 | Active |  | zcash_address; zcash_keys::keys | what zcash_address 0.13.0 encodes (uview) |
| 316 | Unified Addresses and Unified Viewing Keys | R2 | Draft |  | zcash_address 0.14.0; zcash_keys::keys | zu, tu, uvf, uvi; zcash_keys encodes Revision 0 when representable and Revision 2 otherwise |
| 32 | Shielded Hierarchical Deterministic Wallets |  | Final |  | zcash_keys::keys | shielded HD key derivation |
| 320 | Defining an Address Type to which funds can only be sent from Transparent Addresses |  | Active |  | zcash_address | TEX addresses: funds only from transparent sources |
| 173 | Bech32 Format |  | Final |  | zcash_address | Bech32 |

## Payment requests, PCZT

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 321 | Payment Request URIs |  | Active |  | zip321 (components/zip321) | payment request URIs |
| 374 | Partially Created Zcash Transaction Format | R0 | Draft |  | pczt | per-revision |

## Network upgrades

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 200 | Network Upgrade Mechanism |  | Final |  | zcash_protocol::consensus | the upgrade mechanism |
| 252 | Deployment of the NU5 Network Upgrade |  | Final | NU5 activates on mainnet at 1687104 | zcash_protocol::consensus | the NU5 deployment ZIP |
| 253 | Deployment of the NU6 Network Upgrade |  | Final | NU6 activates on mainnet at 2726400 | zcash_protocol::consensus | the NU6 deployment ZIP |
| 255 | Deployment of the NU6.1 Network Upgrade |  | Final | NU6.1 activates on mainnet at 3146400 | zcash_protocol::consensus | the NU6.1 deployment ZIP |
| 256 | Deployment of Consensus Bug Fixes Between NU6.1 and NU6.2 |  | Final |  | zcash_protocol::consensus | consensus bug fixes between NU6.1 and NU6.2; no activation height of its own |
| 257 | Deployment of the Orchard Temporary Vulnerability Mitigation and NU6.2 Network Upgrade |  | Final | NU6.2 activates on mainnet at 3364600 | zcash_protocol::consensus | the NU6.2 deployment ZIP |
| 258 | Deployment of the NU6.3 Network Upgrade |  | Final | NU6.3 activates on mainnet at 3428143 | zcash_protocol::consensus | the NU6.3 deployment ZIP |
| 259 | Deployment of the NU7 Network Upgrade |  | Final | NU7 activates on mainnet at 3543405 | zcash_protocol::consensus | the NU7 deployment ZIP |
| 280 | Deployment of the NU8 Network Upgrade |  | Draft | Draft, and NU8 activates on mainnet at 3685000 | zcash_protocol::consensus | the NU8 deployment ZIP |

## Issuance, funding streams, NSM

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 207 | Funding Streams | R1 | Final | NU6 activates on mainnet at 2726400 | zcash_protocol; zebra-chain parameters/network/subsidy/ (constants/mainnet.rs) | the Canopy and NU6 streams |
| 207 | Funding Streams | R2 | Final | NU7 activates on mainnet at 3543405 | zebra-chain parameters/network/subsidy/ (constants/mainnet.rs) | the NU7 streams |
| 214 | Consensus rules for a Zcash Development Fund | R1 | Final | NU6 activates on mainnet at 2726400 | zebra-chain parameters/network/subsidy/ (check.rs, constants/mainnet.rs) | the Canopy and NU6 rules |
| 214 | Consensus rules for a Zcash Development Fund | R2 | Final | NU6.1 activates on mainnet at 3146400 | zebra-chain parameters/network/subsidy/ (check.rs, constants/mainnet.rs) | the NU6.1 streams of ZIP 1016 |
| 214 | Consensus rules for a Zcash Development Fund | R3 | Final | NU7 activates on mainnet at 3543405 | zebra-chain parameters/network/subsidy/ (check.rs, constants/mainnet.rs) | the NU7 rules |
| 1015 | Block Subsidy Allocation for Non-Direct Development Funding |  | Active |  | zebra-chain parameters/network/subsidy/ (constants/mainnet.rs) | block subsidy allocation for non-direct development funding |
| 2001 | Lockbox Funding Streams |  | Final |  | zebra-chain parameters/network/subsidy/ (constants/mainnet.rs), NU6 lockbox | lockbox funding streams |
| 233 | Network Sustainability Mechanism: Removing Funds From Circulation |  | Draft | Draft, and NU8 activates on mainnet at 3685000 | zcash_primitives::transaction; zebra-chain transaction.rs (zip233_amount) | NSM: removing funds from circulation; a v7 transaction field, not in v6 |
| 234 | Network Sustainability Mechanism: Issuance Smoothing |  | Draft |  | none: zebra at v8.0.1-190 (2026-12-22) does not implement it | NSM: issuance smoothing |
| 235 | Remove 60% of Transaction Fees From Circulation |  | Final | NU7 activates on mainnet at 3543405 | zebra-chain parameters/network/subsidy.rs (nsm_fee_contribution) | NSM: removing part of the transaction fees from circulation |
| 237 | Network Sustainability Mechanism: Halving-Preserving Issuance |  | Final | NU7 activates on mainnet at 3543405 | zebra-chain parameters/network/subsidy.rs (additional_block_subsidy) | NSM: halving-preserving issuance |
| 2008 | Update to `FS_FPF_ZCG_H3` address list |  | Final | NU7 activates on mainnet at 3543405 | zebra-chain parameters/network/subsidy/ (constants/mainnet.rs) | FS_FPF_ZCG_H3 address list; the new recipient is P2PKH and starts at the first address period after the one holding the last pre-NU7 block |

## Shielded protocols

| ZIP | Title | Revision | Status | Deployment | Where | Caveat |
|---|---|---|---|---|---|---|
| 224 | Orchard Shielded Protocol |  | Final |  | orchard | Orchard |
| 212 | Allow Recipient to Derive Ephemeral Secret from Note Plaintext |  | Final |  | sapling-crypto | ephemeral secret derived from the note plaintext |
| 213 | Shielded Coinbase |  | Final |  | zebra-consensus; sapling-crypto, orchard | shielded coinbase |
| 216 | Require Canonical Jubjub Point Encodings |  | Final |  | sapling-crypto | canonical Jubjub point encodings |
