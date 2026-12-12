Mutants not caught before this row: 1; killed by this row: 0; equivalent: 1.

| Location | Mutation | Reason |
|---|---|---|
| `src/float.rs:14`, `Float::from_usize` | `(v << 8) \| u64::from(b)` to `(v << 8) ^ u64::from(b)` | The left shift clears the low eight bits and `b` is a byte whose conversion to `u64` sets no higher bits, so the operands have no overlapping set bits and OR equals XOR for every fold step. |

The reconstructed integer is identical for every `usize` input, so the subsequent
rounding and result bits for both `f32` and `f64` are identical; no distinguishing
regression test exists for this mutation.
