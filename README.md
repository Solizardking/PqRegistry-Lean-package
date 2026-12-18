# PqRegistry

A dependency-free Lean 4 model of a Solana post-quantum public-key commitment registry. It models register, replace, and remove operations and record and instruction encodings. It does not verify post-quantum signatures, hold funds, or prove equivalence with any deployed executable. This is unaudited research.

Run `lake build` with the toolchain pinned in `lean-toolchain`.

Source provenance: extracted from the SolanaOS PQ registry formalization at revision `3466d80d8ff9c66688b75063288401800085b4f4`. Lean source is unchanged; the package is distributed independently, without the executable conformance harness or deployment code. Apache-2.0; see LICENSE.
