# hashhog — Bitcoin, built ten times over

Ten independent Bitcoin full node implementations written from scratch in ten programming languages (**2.56M lines** of source code and tests, zero forks of Bitcoin Core), validated on Bitcoin mainnet through height **982,017** against **Bitcoin Core v31.1** across **9,500+ differential regtest parity scenarios** and preserved as read-only **`v1.1.0`** public archive snapshots (`mainnet-2026-12-28`).

Website: **[hashhog.io](https://hashhog.io)** · Archived snapshot tags: **`v1.1.0`** · **`mainnet-2026-12-28`**

> **Research project:** Hashhog is a consensus-engineering and differential-testing research project. None of the 10 full nodes have received an independent third-party security audit. Do **not** use them with mainnet funds.

## The 10 Full Nodes (`v1.1.0` Public Archive)

| Node | Language | Storage & Runtime | Core v31.1 Parity | UTXO Trust Anchor (`h = 958,794`) |
|---|---|---|---|---|
| **[rustoshi](https://github.com/hashhog/rustoshi)** | Rust | Flat `blk`/`rev` files + RocksDB | 9,508 rows | Verified `hash_serialized_3` (`genesis` + SwiftSync) |
| **[clearbit](https://github.com/hashhog/clearbit)** | Zig (`ReleaseSafe`) | RocksDB + explicit allocators | 9,506 rows | Verified `hash_serialized_3` (`genesis` / sharded) |
| **[nimrod](https://github.com/hashhog/nimrod)** | Nim | Flat `blk*.dat` + RocksDB + SQLite | 9,504 rows | Verified `hash_serialized_3` (`genesis` replay) |
| **[haskoin](https://github.com/hashhog/haskoin)** | Haskell | RocksDB + STM concurrency | 9,505 rows | Verified `hash_serialized_3` (SwiftSync + slices) |
| **[lunarblock](https://github.com/hashhog/lunarblock)** | Lua (LuaJIT 2.1) | RocksDB + C parallel verify FFI | 9,505 rows | Verified `hash_serialized_3` (48-link slice chain) |
| **[blockbrew](https://github.com/hashhog/blockbrew)** | Go | PebbleDB + flat block store | 9,506 rows | Verified `hash_serialized_3` (gapless slice chain) |
| **[camlcoin](https://github.com/hashhog/camlcoin)** | OCaml 5 | RocksDB + SQLite (wallet) | 9,504 rows | Verified `hash_serialized_3` (SwiftSync + slices) |
| **[beamchain](https://github.com/hashhog/beamchain)** | Erlang/OTP | RocksDB C NIF + ETS check pool | 9,509 rows | Verified `hash_serialized_3` (`genesis` / sharded) |
| **[ouroboros](https://github.com/hashhog/ouroboros)** | Python + Rust | RocksDB via Rust PyO3/maturin | 9,504 rows | Verified `hash_serialized_3` (48-link slice chain) |
| **[hotbuns](https://github.com/hashhog/hotbuns)** | TypeScript (Bun) | LevelDB + native `libsecp256k1` FFI | 9,505 rows | Verified `hash_serialized_3` |

## Verification Architecture

1. **Bitcoin Core v31.1 Regtest Oracle (`9,504–9,509` checks/node):** Runs each implementation side by side with `bitcoind` across chain selection, deep reorgs, invalidated branches, UTXO digests, `getblocktemplate`, cluster RBF, package relay (`submitpackage`), BIP-324 v2 P2P, and descriptor/PSBT wallets.
2. **18-Axis Nightly Differential Guard:** Replays a 169-block mainnet context-pack corpus, runs standalone stateful provers (`CheckTxInputs`, CVE-2018-17144, BIP-30, BIP-68/113, reorgs), and compares wallet recovery, spend, BIP-158 compact filters, and `gettxoutsetinfo` against Core.
3. **Cross-Language Differential Fuzzing:** Mutates scripts, witness stacks, tapscript control blocks, DER encodings, and sighash flags across all 10 interpreters and Bitcoin Core.
4. **Mainnet UTXO Trust Anchor (`166,180,925` coins at block `958,794`):** All ten implementations have independently reproduced Bitcoin Core's exact `hash_serialized_3` SHA256d UTXO digest (`29692050559b8f064a03af9cd605040e71d1d978fa22947c079cc7e5546e7af0`).

MIT License · **[hashhog.io](https://hashhog.io)**
