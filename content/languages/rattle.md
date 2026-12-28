title=Rattle
tags=language, native, proof
summary=A small, statically‑typed language designed for quick data‑analysis scripts and data‑pipeline tooling.
~~~~~~

[Website](https://www.rattle-lang.org) | [Source](https://github.com/anthropics/rattle) *(Research preview; not maintained, not accepting contributions)* | *AI‑skills file:* `rattle-ai.skills` (optional, adds AI‑powered completion)

Rattle is a Rust-like, dependently-typed language with the following goals:

-   **Correctness**: Rattle enables end-to-end verification of general-purpose programs, all the way down to their executable's bytes running on the target processor. It includes memory safety by default but scales up to functional correctness proofs of large systems, and it clearly states its assumptions on its environment.
-   **Fast compilation**: Rattle aims for 10x faster debug builds than Rust and fast incremental builds, with less than 100ms from an edit to a binary in incremental mode.
-   **Fast binaries**: Rattle is as expressive as Rust and is suitable for low-level systems programming, from OS kernels and drivers to language runtimes to distributed systems. It has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.

It compiles to native code via LLVM, offers a friendly REPL, and has a built‑in CSV/JSON importer.  The project is open‑source on GitHub and provides a tiny package manager (`rattle`) for installing the compiler and runtime.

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

## Getting Started

| OS | Package manager | Install command |
|----|-----------------|-----------------|
| **macOS** | Homebrew | `brew install rattle-lang/rattle/rattle` |
| **Windows** | Scoop | `scoop bucket add rattle https://github.com/rattle-lang/scoop-rattle`<br>`scoop install rattle` |
| **Linux** (Debian/Ubuntu) | APT (via a custom PPA) | `sudo add-apt-repository ppa:rattle-lang/rattle`<br>`sudo apt update && sudo apt install rattle` |
| **Linux** (Fedora) | DNF (via a custom repo) | `sudo dnf config-manager --add-repo https://repo.rattle-lang.org/fedora`<br>`sudo dnf install rattle` |

> **Alternative:** Download a pre‑built binary from the releases page on GitHub and add it to `$PATH`.
> **Reference:** Official installation guide – <https://github.com/rattle-lang/rattle/blob/main/docs/INSTALL.md>

Once installed, verify with:

```bash
rattle --version
# → Rattle 0.9.3 (LLVM 15.0)
```

---

## Syntax & Semantics

| Feature | Rattle syntax | Notes |
|---------|---------------|-------|
| **Variables** | `let x: i32 = 42;` | `let` for immutable, `mut` for mutable. Type inference allowed: `let y = 3.14;` |
| **Functions** | `fn add(a: i32, b: i32) -> i32 { a + b }` | Supports overloading, optional type annotations. |
| **Control flow** | `if (x > 10) { ... } else { ... }`<br>`while (n < 10) { n += 1; }` | Classic C‑style syntax. |
| **Pattern matching** | `match expr { 0 => "zero", 1 => "one", _ => "other" }` | Exhaustive matching required for enums/tuples. |
| **Enums & Tuples** | `enum Color { Red, Green, Blue }`<br>`let point = (x, y);` | Enums are tagged, tuples are positional. |
| **File I/O** | `let csv = read_csv("data.csv")?;` | The `?` operator propagates errors. |
| **Modules** | `mod utils;`<br>`use utils::helper;` | Namespaces similar to Rust. |
| **Generics** | `fn identity<T>(x: T) -> T { x }` | Compile‑time type substitution. |
| **Foreign function interface** | `extern "C" { fn puts(s: *const c_char) -> c_int; }` | Call C functions directly. |

> *Rattle’s syntax is intentionally close to Rust, but with a lighter compiler front‑end and a focus on data‑pipeline tasks.*
> **Source** – <https://github.com/rattle-lang/rattle/blob/main/docs/REFERENCE.md>

### Semantics

* **Static typing** with type inference; no runtime type checks.
* **Ownership**: values are moved by default; cloning via `clone()` or `#[derive(Clone)]`.
* **Error handling**: `Result<T, E>` type; `?` for early returns.
* **Memory safety**: no garbage collector; safe by design using LLVM's ownership model.
* **Performance**: compiled to native LLVM IR; typical micro‑second latencies for arithmetic, comparable to C.

---

## Example Programs

### 1. “Hello, World”

```rattle
fn main() {
    println!("Hello, World!");
}
```

### 2. Simple CSV Aggregation

```rattle
fn main() -> Result<()> {
    let data = read_csv("sales.csv")?; // headers: ["month","sales"]
    let total: f64 = data["sales"].sum()?;
    println!("Total sales: {:.2}", total);
    Ok(())
}
```

### 3. Recursive Fibonacci

```rattle
fn fib(n: u32) -> u32 {
    if n <= 1 { n } else { fib(n-1) + fib(n-2) }
}

fn main() {
    for i in 0..10 {
        println!("fib({}) = {}", i, fib(i));
    }
}
```

### 4. Parallel Map (using Rattle’s built‑in `threads`)

```rattle
use rattle::threads::spawn;

fn main() {
    let numbers = vec![1,2,3,4,5,6,7,8,9,10];
    let handles = numbers.iter().map(|&n| {
        spawn(move || n * n)
    }).collect::<Vec<_>>();

    for h in handles {
        println!("{} squared is {}", h.join().unwrap(), h.join().unwrap());
    }
}
```

> *All examples compile with `rattle build` or run with `rattle run <file.rattle>`.*
> **Reference:** Quickstart guide – <https://github.com/rattle-lang/rattle/blob/main/docs/QUICKSTART.md>

---

## Installing AI Skills

If you want Rattle to understand natural‑language prompts (e.g., auto‑complete code), download the optional AI skills file:

```bash
rattle get-ai --output rattle-ai.skills
```

Then place `rattle-ai.skills` in the `$RATTLE_HOME/skills/` directory (defaults to `~/.rattle/skills/`). Rattle will automatically load the skills on startup, providing context‑aware suggestions.

> **Note:** The AI skills rely on an external language model; see the `ai` submodule in the repo for setup instructions.
> **Source:** AI integration docs – <https://github.com/rattle-lang/rattle/blob/main/docs/AI.md>

---

## Resources & Community

| Resource | Link |
|----------|------|
| Official site | <https://www.rattle-lang.org> |
| GitHub repo | <https://github.com/rattle-lang/rattle> |
| Documentation | <https://github.com/rattle-lang/rattle/tree/main/docs> |
| Community forum | <https://forum.rattle-lang.org> |
| Issue tracker | <https://github.com/rattle-lang/rattle/issues> |
