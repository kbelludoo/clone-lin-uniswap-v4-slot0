# clone-lin-uniswap-v4-slot0

Experimental **LIN** clone of Uniswap v4 `Slot0` leftover (uint64-scale
packed sqrtPrice/tick/protocolFee/lpFee).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/types/Slot0.sol` sha256 `378b45486644dc7e49726358e83d0e2fffdaee088d18cac1a3df00d02c3635b4` blob `bd440d586a20ff483c0fcf93a04fb4794e54d10e`
  - License MIT. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_slot0.lin`](src/lin_uniswap_v4_slot0.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_slot0_c11.c`](test/oracles/uniswap_v4_slot0_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_slot0_kernel.c`](test/oracles/uniswap_v4_slot0_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_slot0/` and `make uniswap-v4-slot0-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint160. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale, 16+16+16+15 pack leftover of 160+24+24+24 Slot0;
lpFee is 15-bit because 16-bit at offset 48 overflows i64):

| id | inputs | result |
|---|---|---|
| pack(1,2,3,4) | sp=1 tick=2 pf=3 lp=4 | **1125912791875585** |
| unpack | slot=1125912791875585 | sqrt=**1** tick=**2** pf=**3** lp=**4** |
| pack(1,-2,0,3000) | tick=-2 lp=3000 | **844424934426804225** unpacks 1\|-2\|0\|3000 |
| pack(256,0,1000,3000) | 0.1% protocol + 0.30% lp leftover | **844429225099264256** |
| set_sqrt 9 | slot pack(1,2,3,4) | **1125912791875593** |
| WAD / sqrt>65535 / lp>32767 | | **ok=0** |

sqrtPrice / tick / protocolFee / lpFee are arguments (Solidity uses Yul
`and`/`shr`/`signextend`/`shl` of uint160/int24/uint24 packed in bytes32).
Distinct from BalanceDelta leftover (signed pair pack), ProtocolFeeLibrary
leftover (12+12 split), and LPFeeLibrary leftover (dynamic-flag).

## Reproduce proofs (in lin-open)

```
make uniswap-v4-slot0-proof
```

## Not claimed

Yul / `uint160` / `uint24` / `int24` / `bytes32` / `signextend` / `shl` 160.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
BalanceDelta leftover (cloned separately). ProtocolFeeLibrary leftover
(cloned separately). LPFeeLibrary leftover (cloned separately).
