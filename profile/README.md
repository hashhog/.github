# hashhog

Ten independent Bitcoin full-node implementations written from scratch in Rust, Go, Zig, Nim, OCaml 5, Erlang/OTP, TypeScript (Bun), Python + Rust, Lua (LuaJIT 2.1), and Haskell (2.56M lines of source and tests, zero forks of Bitcoin Core). Validated against Bitcoin Core `v31.1.0` and live Bitcoin mainnet through block 982,017. All 10 repositories are released under the MIT license as read-only `v1.1.0` research archives (December 28, 2026 mainnet soak commits tagged `mainnet-2026-12-28`).

> **Research artifact (un-audited):** None of the 10 implementations have received an external third-party security audit. Do not use them to hold or validate mainnet funds.

## Implementations and Measured Mainnet Profile

Every implementation below independently reproduced Bitcoin Core `v31.1.0`'s exact `gettxoutsetinfo` `hash_serialized_3` SHA256d UTXO commitment (`29692050559b8f064a03af9cd605040e71d1d978fa22947c079cc7e5546e7af0`) across 166,180,925 unspent outputs at mainnet block 958,794 with full script verification enabled (`assumevalid=0`), and passed the side-by-side `bitcoind` `v31.1.0` regtest suite (~9,500 automated checks covering chain selection, multi-block reorgs, 19/19 operator JSON-RPC methods, and 16/16 descriptor/PSBT wallet spend and fee-fallback checks).

In the table below, **Historical UTXO Verification** distinguishes continuous single-process validation from block 0 to 958,794 (*Full genesis replay*) from parallel block-interval validation where each interval's ending UTXO hash matches the next interval's starting hash from block 0 to 958,794 (*Chained range replay*). **Mainnet RSS** reports steady-state resident memory measured on the live mainnet daemon near block 982,017. **Dec 28 Release Gates** reports how many of the 7 automated release criteria held simultaneously at the December 28, 2026 snapshot (see *Explicit Trade-Offs & Caveats* below).

| Repository | Language & Storage | Historical UTXO Verification (0..958,794) | Mainnet RSS | Dec 28 Release Gates |
|---|---|---|---|---|
| **[rustoshi](https://github.com/hashhog/rustoshi)** | Rust · flat `blk`/`rev` files + RocksDB | Full genesis replay (`assumevalid=0`) | 1.73 GiB | **7/7** (4 s median, 119 s max / 1,000 blocks) |
| **[blockbrew](https://github.com/hashhog/blockbrew)** | Go · PebbleDB + flat block store (`-dbcache=8192`) | Chained range replay (`assumevalid=0`) | 3.52 GiB | **7/7** (1,000 blocks within 120 s) |
| **[clearbit](https://github.com/hashhog/clearbit)** | Zig (`ReleaseSafe`) · RocksDB C ABI (`--dbcache=4096`) | Full genesis replay (`assumevalid=0`) | 7.91 GiB | **7/7** (8 s median / 1,000 blocks) |
| **[nimrod](https://github.com/hashhog/nimrod)** | Nim · flat `blk*.dat` + RocksDB + SQLite | Full genesis replay (`assumevalid=0`) | 1.75 GiB | **6/7** (live 1,000-block window incomplete) |
| **[beamchain](https://github.com/hashhog/beamchain)** | Erlang/OTP · RocksDB C++ NIF + ETS pool | Full genesis replay (`assumevalid=0`) | 2.85 GiB | **6/7** (live 1,000-block window incomplete) |
| **[camlcoin](https://github.com/hashhog/camlcoin)** | OCaml 5 · RocksDB + SQLite wallet | Chained range replay (`assumevalid=0`) | 3.47 GiB | **5/7** (live 1,000-block + 24h 8-peer window) |
| **[ouroboros](https://github.com/hashhog/ouroboros)** | Python 3.13 + Rust PyO3 · RocksDB | Chained range replay (`assumevalid=0`) | 4.58 GiB | **6/7** (live 1,000-block window incomplete) |
| **[hotbuns](https://github.com/hashhog/hotbuns)** | TypeScript (Bun) · LevelDB + `libsecp256k1` FFI | Snapshot-anchored UTXO verification | 6.64 GiB | **6/7** (live 1,000-block window incomplete) |
| **[haskoin](https://github.com/hashhog/haskoin)** | Haskell (GHC) · RocksDB + STM concurrency | Chained range replay (`assumevalid=0`) | 8.27 GiB | **6/7** (live 1,000-block window incomplete) |
| **[lunarblock](https://github.com/hashhog/lunarblock)** | Lua (LuaJIT 2.1) · RocksDB + C FFI (`--dbcache 4096`) | Chained range replay (`assumevalid=0`) | 10.92 GiB | **6/7** (live 1,000-block window incomplete) |

## How Equivalence Was Tested

1. **Block 958,794 Mainnet UTXO Commitment:** All 10 implementations verified mainnet transactions to height 958,794 and matched Bitcoin Core's SHA256d `hash_serialized_3` digest over all 166,180,925 unspent outputs.
2. **Side-by-Side Bitcoin Core `v31.1.0` Regtest Suite (~9,500 checks per node):** Automated differential harness running each binary alongside `bitcoind` across competing forks, invalidated branches, `getblocktemplate`, cluster RBF, package relay (`submitpackage`), BIP-152 compact blocks, BIP-324 v2 P2P encryption, BIP-158 compact block filters, and wallet recovery/spend flows (including negative fee-estimation controls without `--fallbackfee`).
3. **Historical Mainnet Edge-Case & CVE Regressions (169 blocks):** Deterministic replay of 169 historical mainnet edge-case blocks bundled with their input UTXOs, paired with targeted exploit checks covering duplicate-input inflation (CVE-2018-17144), coinbase txid collisions (BIP-30), relative locktimes (BIP-68 / BIP-113), script/Tapscript witness mutations, DER signature encodings, and sighash flags.
4. **Live Mainnet Tip-Following Soak (7 criteria):** Monitored per-block validation delay against a local Bitcoin Core `v31.1.0` control node through block 982,017, checking zero `bestblockhash` disagreements, 72-hour post-warmup RSS stability (< 2% growth/day), sub-10-minute cold restarts, and 24-hour outbound full-relay peer counts (>= 8 peers every hour).

## Local Verification

Each repository builds and runs its test suite standalone at tag `v1.1.0` (see `docs/building.md` and `docs/status.md` in each repo for language toolchain dependencies and block 958,794 UTXO reproduction):

```bash
git clone --branch v1.1.0 https://github.com/hashhog/rustoshi.git && cd rustoshi
cargo build --release
cargo test --workspace
```

## Explicit Trade-Offs & Caveats

- **Live Tail-Latency and Memory Spread Across Runtimes (3/10 at 7/7 vs. 7/10 at 5/7–6/7):** Passing the live keep-up criterion (`1b`) required validating 1,000 consecutive live mainnet blocks within 120 seconds of Bitcoin Core (< 10 s median) on the currently deployed commit while sharing a single 32-thread host across all 10 nodes and `bitcoind`. Three compiled implementations (`rustoshi`, `blockbrew`, `clearbit`) met all 7/7 criteria simultaneously on December 28, 2026. The other 7 implementations passed historical UTXO consensus, regtest parity, RPC, wallet, and 7-night conformance gates, while missing that rolling 1,000-block latency/warmup window (`camlcoin` also dipped below the 8-peer outbound full-relay floor during one 24-hour sample window). Managed and JIT runtimes (`lunarblock` at 10.92 GiB, `haskoin` at 8.27 GiB, `hotbuns` at 6.64 GiB, `ouroboros` at 4.58 GiB) require 2x–6x more resident memory than `rustoshi` (1.73 GiB) or `nimrod` (1.75 GiB) and exhibit wider GC or LevelDB/RocksDB compaction latency spikes on dense blocks.
- **Consensus Parity vs. Mempool Policy Differences:** Zero open consensus-validity divergences (block validity, chainwork selection, reorg outcome, or UTXO state) remained against Bitcoin Core `v31.1.0` at freeze. Bounded mempool-policy and RPC-shape differences (such as sub-sat/kvB cluster-RBF tie-breaking and fee-estimator bucket warmup) are classified explicitly in each repository's status docs.
- **Read-Only Archive:** All 10 node repositories are archived read-only at `v1.1.0` and are not accepting issues or pull requests.

MIT License · **[hashhog.io](https://hashhog.io)**
