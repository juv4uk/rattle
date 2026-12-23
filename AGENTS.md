# Working with this repository

Rattle is a Rust-like language whose contracts and proofs are written in AnTT, a proof assistant. Neither is Rust, Lean or Agda, so read the matching skill before you write any.

| To write | Read |
|---|---|
| Rattle code, contracts or proofs (`.rt` files, `specs/`, `proofs/`) | [skills/rattle/SKILL.md](skills/rattle/SKILL.md), then the one below |
| AnTT definitions or proofs (`.antt` files) | [skills/antt/SKILL.md](skills/antt/SKILL.md) |

Before changing surface syntax, type checking, lowering or target support, read the [design discipline inspired by Niklaus Wirth](rattle/docs/WIRTH-DESIGN-DISCIPLINE.uk.md). Keep the source-to-MIR semantic boundary explicit; do not promote a feature to Core without its specification, proof or independent validation, and tests.

The compiler has to be [built from source](rattle/README.md#building-from-source) first, which takes hours. Check for `rattle/build/rattle` before you start that.
