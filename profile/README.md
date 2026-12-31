# hashhog

Ten independent Bitcoin full-node implementations written from scratch in Rust, Go, Zig, Nim, OCaml 5, Erlang/OTP, TypeScript (Bun), Python + Rust, Lua (LuaJIT 2.1), and Haskell (2.56M lines of source and tests, zero forks of Bitcoin Core). Validated against Bitcoin Core `v31.1.0` and live Bitcoin mainnet through block 982,017. All 10 repositories are released under the MIT license as read-only `v1.1.0` research archives (December 28, 2026 mainnet soak commits tagged `mainnet-2026-12-28`).

> **Research artifact (un-audited):** None of the 10 implementations have received an external third-party security audit. Do not use them to hold or validate mainnet funds.

## Implementations and Measured Mainnet Profile

Every implementation below independently reproduced Bitcoin Core `v31.1.0`'s exact `gettxoutsetinfo` `hash_serialized_3` SHA256d UTXO commitment (`29692050559b8f064a03af9cd605040e71d1d978fa22947c079cc7e5546e7af0`) across 166,180,925 unspent outputs at mainnet block 958,794 with full script verification enabled (`assumevalid=0`), and passed the side-by-side `bitcoind` `v31.1.0` regtest suite (~9,500 automated checks covering chain selection, multi-block reorgs, 19/19 operator JSON-RPC methods, and 16/16 descriptor/PSBT wallet spend and fee-fallback checks).

In the table below, **Historical UTXO Verification** distinguishes continuous single-process validation from block 0 to 958,794 (*Full genesis replay*) from parallel block-interval validation where each interval's ending UTXO hash matches the next interval's starting hash from block 0 to 958,794 (*Chained range replay*). **Mainnet RSS** reports steady-state resident memory measured on the live mainnet daemon near block 982,017. **1,000-Block Live Tip Soak** reports whether the running node met every live operational threshold simultaneously at the December 28, 2026 snapshot: validating 1,000 consecutive live blocks within 120 seconds of Bitcoin Core (< 10 s median), zero tip-hash disagreements, < 2%/day 72-hour RSS growth, <= 10-minute cold-restart recovery, and >= 8 outbound full-relay peers every hour on a shared 32-thread host.

| Repository | Language & Storage | Historical UTXO Verification (0..958,794) | Mainnet RSS | 1,000-Block Live Tip Soak |
|---|---|---|---|---|
| **[rustoshi](https://github.com/hashhog/rustoshi)** | Rust · flat `blk`/`rev` files + RocksDB | Full genesis replay (`assumevalid=0`) | 1.73 GiB | **Passed** (4 s median, 119 s max) |
| **[blockbrew](https://github.com/hashhog/blockbrew)** | Go · PebbleDB + flat block store (`-dbcache=8192`) | Chained range replay (`assumevalid=0`) | 3.52 GiB | **Passed** (< 10 s median, <= 120 s max) |
| **[clearbit](https://github.com/hashhog/clearbit)** | Zig (`ReleaseSafe`) · RocksDB C ABI (`--dbcache=4096`) | Full genesis replay (`assumevalid=0`) | 7.91 GiB | **Passed** (8 s median, <= 120 s max) |
| **[nimrod](https://github.com/hashhog/nimrod)** | Nim · flat `blk*.dat` + RocksDB + SQLite | Full genesis replay (`assumevalid=0`) | 1.75 GiB | **Partial** (> 120 s tail / 72h RSS warmup) |
| **[beamchain](https://github.com/hashhog/beamchain)** | Erlang/OTP · RocksDB C++ NIF + ETS pool | Full genesis replay (`assumevalid=0`) | 2.85 GiB | **Partial** (> 120 s tail / 72h RSS warmup) |
| **[camlcoin](https://github.com/hashhog/camlcoin)** | OCaml 5 · RocksDB + SQLite wallet | Chained range replay (`assumevalid=0`) | 3.47 GiB | **Partial** (6 s median; < 8 peers in 1/24 h) |
| **[ouroboros](https://github.com/hashhog/ouroboros)** | Python 3.13 + Rust PyO3 · RocksDB | Chained range replay (`assumevalid=0`) | 4.58 GiB | **Partial** (9.5 s median; 1,000-block count incomplete) |
| **[hotbuns](https://github.com/hashhog/hotbuns)** | TypeScript (Bun) · LevelDB + `libsecp256k1` FFI | Snapshot-anchored UTXO verification | 6.64 GiB | **Partial** (RPC event-loop delay during LevelDB warmup) |
| **[haskoin](https://github.com/hashhog/haskoin)** | Haskell (GHC) · RocksDB + STM concurrency | Chained range replay (`assumevalid=0`) | 8.27 GiB | **Partial** (> 120 s tail / 72h RSS warmup) |
| **[lunarblock](https://github.com/hashhog/lunarblock)** | Lua (LuaJIT 2.1) · RocksDB + C FFI (`--dbcache 4096`) | Chained range replay (`assumevalid=0`) | 10.92 GiB | **Partial** (> 120 s tail / LuaJIT GC & RSS) |

## How Equivalence Was Tested

1. **Block 958,794 Mainnet UTXO Commitment:** All 10 implementations verified mainnet transactions to height 958,794 and matched Bitcoin Core's SHA256d `hash_serialized_3` digest over all 166,180,925 unspent outputs.
2. **Side-by-Side Bitcoin Core `v31.1.0` Regtest Suite (~9,500 checks per node):** Automated differential harness running each binary alongside `bitcoind` across competing forks, invalidated branches, `getblocktemplate`, cluster RBF, package relay (`submitpackage`), BIP-152 compact blocks, BIP-324 v2 P2P encryption, BIP-158 compact block filters, and wallet recovery/spend flows (including negative fee-estimation controls without `--fallbackfee`).
3. **Historical Mainnet Edge-Case & CVE Regressions (169 blocks):** Deterministic replay of 169 historical mainnet edge-case blocks bundled with their input UTXOs, paired with targeted exploit checks covering duplicate-input inflation (CVE-2018-17144), coinbase txid collisions (BIP-30), relative locktimes (BIP-68 / BIP-113), script/Tapscript witness mutations, DER signature encodings, and sighash flags.
4. **Live Mainnet Tip-Following Soak:** Monitored per-block validation delay against a local Bitcoin Core `v31.1.0` control node through block 982,017, checking zero `bestblockhash` disagreements, 72-hour post-warmup RSS stability (< 2% growth/day), sub-10-minute cold restarts, and 24-hour outbound full-relay peer counts (>= 8 peers every hour).

## Local Verification

Each repository builds and runs its test suite standalone at tag `v1.1.0` (see `docs/building.md` and `docs/status.md` in each repo for language toolchain dependencies and block 958,794 UTXO reproduction):

```bash
git clone --branch v1.1.0 https://github.com/hashhog/rustoshi.git && cd rustoshi
cargo build --release
cargo test --workspace
```

## Explicit Trade-Offs & Caveats

- **Live Tail-Latency and Memory Spread Across Runtimes (3/10 passing full 1,000-block live soak):** All 10 implementations matched historical UTXO consensus to block 958,794 and passed the `bitcoind` `v31.1.0` regtest, JSON-RPC, and wallet suites. Under live mainnet load—with all 10 nodes and `bitcoind` running concurrently on one 32-thread Linux host—three compiled systems implementations (`rustoshi`, `blockbrew`, `clearbit`) met every live keep-up threshold simultaneously across 1,000 consecutive blocks through height 982,017. The remaining seven implementations stayed in consensus with Bitcoin Core while missing at least one rolling live-soak window at freeze: post-deploy block count still below 1,000 (`ouroboros`), single-threaded JS RPC polling delay during LevelDB warmup (`hotbuns`), dipping below 8 outbound full-relay peers during one 24-hour sample (`camlcoin`), or occasional > 120-second block-validation spikes and 72-hour cache-warmup RSS slopes above 2%/day (`nimrod`, `beamchain`, `haskoin`, `lunarblock`). Managed and JIT runtimes (`lunarblock` at 10.92 GiB, `haskoin` at 8.27 GiB, `hotbuns` at 6.64 GiB, `ouroboros` at 4.58 GiB) also require 2x–6x more resident memory than `rustoshi` (1.73 GiB) or `nimrod` (1.75 GiB).
- **Consensus Parity vs. Mempool Policy Differences:** Zero open consensus-validity divergences (block validity, chainwork selection, reorg outcome, or UTXO state) remained against Bitcoin Core `v31.1.0` at freeze. Bounded mempool-policy and RPC-shape differences (such as sub-sat/kvB cluster-RBF tie-breaking and fee-estimator bucket warmup) are classified explicitly in each repository's status docs.
- **Read-Only Archive:** All 10 node repositories are archived read-only at `v1.1.0` and are not accepting issues or pull requests.

MIT License · **[hashhog.io](https://hashhog.io)**
