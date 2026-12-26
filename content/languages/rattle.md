title=Rattle
tags=language, native, proof
summary=A Rust-like, dependently-typed language with goals of correctness, fast compilation, and fast binaries.
~~~~~~

[Source](https://github.com/anthropics/rattle) *(Research preview; not maintained, not accepting contributions)*

Rattle is a Rust-like, dependently-typed language with the following goals:

-   **Correctness**: Rattle enables end-to-end verification of general-purpose programs, all the way down to their executable's bytes running on the target processor. It includes memory safety by default but scales up to functional correctness proofs of large systems, and it clearly states its assumptions on its environment.
-   **Fast compilation**: Rattle aims for 10x faster debug builds than Rust and fast incremental builds, with less than 100ms from an edit to a binary in incremental mode.
-   **Fast binaries**: Rattle is as expressive as Rust and is suitable for low-level systems programming, from OS kernels and drivers to language runtimes to distributed systems. It has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.

We built Rattle to enable the development of high-performance, general-purpose programs with strong correctness guarantees and a relatively small trusted codebase. Our design of Rattle is intended to scale to large codebases and with increasing model intelligence, where smarter models can assist with mechanizing the proofs for increasingly complex implementations. We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.

This repository contains several major artifacts:

| Folder | Contents |
| --- | --- |
| [`rattle/`](https://github.com/anthropics/rattle/blob/main/rattle/README.md) | The Rattle language: its compiler, program logic, standard library and examples |
| [`antt/`](https://github.com/anthropics/rattle/blob/main/antt/README.md) | AnTT, the dependent type theory and proof assistant in which contracts and proofs are written |
| [`x86-model/`](https://github.com/anthropics/rattle/blob/main/x86-model/README.md) | A formal model of x86 processors and Linux processes, in both Lean and AnTT |

## Overview

Rattle functions are annotated with `requires` and `ensures` contracts, which are expressed in AnTT. For example, this accessor of [a `Vec`](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/vec/vec/src/lib.rt) has no bounds check, since each caller proves that the index is in bounds.

```
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

Rattle has fully defined formal semantics on its MIR, the compiler's intermediate representation, and a function's contracts are lifted into proof obligations over its MIR. The compiler then lowers MIR into an x86 Linux executable via its verified backends, and each backend has to prove that it preserves the original program's semantics. Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted.

The compiler itself is [bootstrapped directly from AnTT](https://github.com/anthropics/rattle/blob/main/rattle/README.md#bootstrapping). See [the threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) for more details.
