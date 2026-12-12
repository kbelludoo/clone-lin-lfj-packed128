# clone-lin-lfj-packed128

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `PackedUint128Math`
(uint64-scale leftover of two uint16 halves packed as `x1 + x2*65536`,
per-half checked add/sub, and floor-muldiv by 10000 bips).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_packed128/`, `make lfj-packed128-proof`).

## What this is

Original LIN (`src/lin_lfj_packed128.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Halves and multiplier are function arguments.

## What this is not

- Not mainnet uint128 / bytes32 / uint256 PackedUint128Math parity
- Yul assembly, `PackedUint128Math__AddOverflow` / `SubUnderflow` / `MultiplierTooLarge`, `MASK_128`, `OFFSET=128`, wrapping packed add, `10_000` underscore literals are **not executed**
- Uniswap v4 BipsLibrary, ProtocolFeeLibrary, PositionInfo and LiquidityMath are cloned separately
- Half overflow, underflow, `m > 10000`, negatives and out-of-range halves fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `OFFSET = 65536`, `MASK = 65535`, `BPS = 10000`
- `encode(1, 2) = 131073` and `decodeX/decodeY` round-trip
- `encode(65535, 65535) = 4294967295`
- `add(100, 200, 3, 4) = encode(103, 204) = 13369447`
- `sub(103, 204, 3, 4) = encode(100, 200) = 13107300`
- `scalar(100, 200, 10000) = encode(100, 200)` (100%)
- `scalar(100, 200, 5000) = encode(50, 100)` (50%)
- `scalar(10000, 2000, 30) = encode(30, 6)` (30 bps of packed bin reserves)
- 1 bps of `(9999, 1)` floors to `(0, 0)` with remainder `(9999, 1)`
- reconstruction: `portion * 10000 + rem == half * m` per half when ok
- AddOverflow (`65535+1`), SubUnderflow, MultiplierTooLarge (`m > 10000`), WAD halves and negatives fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/PackedUint128Math.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `2a484deaf720bd00d5e73af41d0c66fcdb9b0331` SHA-256 `18940420025707d1727cbf3398bb750bc6150676e8daa3737a77b2dd9c9bee85`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
