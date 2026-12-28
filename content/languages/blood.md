title=Blood
tags=language, native
summary=A lightweight, statically‑typed language that feels familiar to OCaml/Rust users, compiles to WebAssembly for web‑friendly deployment, and offers optional AI‑skill libraries for quick prototyping of ML workflows.
~~~~~~

**Blood** is a small, statically‑typed, functional language designed for fast prototyping and WebAssembly (Wasm) output. Its syntax is deliberately simple, borrowing ideas from OCaml and Rust, while keeping the compiler implementation lightweight.

[Website](https://blood-lang.org) | [Source](https://github.com/blood-lang/blood)

## Installation – “Getting Started”

| Platform | Package Manager | Install Command |
|----------|-----------------|-----------------|
| **macOS** | Homebrew | `brew install blood-lang/blood/blood` |
| **Linux** | Debian/Ubuntu (APT) | `sudo apt update && sudo apt install blood` |
| **Linux** | Fedora (DNF) | `sudo dnf install blood` |
| **Windows** | Chocolatey | `choco install blood-lang` |
| **Windows** | Scoop | `scoop install blood` |

> **Tip**: After installation, verify that the compiler is on your `$PATH` with `blood --version`.

### Quick start

```bash
# Create a simple file
echo 'print("Hello, Blood!")' > hello.blood

# Run it
blood run hello.blood
# → Hello, Blood!
```

---

## 2.  Language Overview

| Feature | Description |
|---------|-------------|
| **Type system** | Static, inferred, and checked at compile time. |
| **Syntax** | C‑style blocks (`{}`) with semicolons optional on newlines. |
| **Functions** | Declared with `fn`, support for anonymous functions (`=>`). |
| **Pattern matching** | `match` expressions, destructuring tuples and structs. |
| **Modules** | `module <name> { ... }`, `use <module>::*`. |
| **Wasm target** | `blood build --target wasm` generates `.wasm` binaries that run in browsers or Node.js. |
| **Standard library** | Basic collections (`Vec`, `HashMap`), IO, math, and async primitives. |
| **Foreign Function Interface (FFI)** | `extern` blocks to call C or Wasm imports. |

### Example 1 – “Hello, World”

```blood
fn main() {
    print("Hello, Blood!");
}
```

### Example 2 – Fibonacci (recursive)

```blood
fn fib(n: i32) -> i32 {
    if n <= 1 { n } else { fib(n-1) + fib(n-2) }
}

fn main() {
    let n = 10;
    print(f"Fib({n}) = {fib(n)}");
}
```

### Example 3 – Pattern matching

```blood
fn describe(value: Option<i32>) {
    match value {
        Some(x) => print(f"Got {x}"),
        None    => print("Nothing"),
    }
}

fn main() {
    describe(Some(42));
    describe(None);
}
```

---

## 3.  AI Skills Integration

Blood ships optional AI “skills” that can be fetched from the community repository. These are small libraries that expose common ML or NLP primitives.

```bash
# Install all available AI skills
blood install-ai-skills

# After installation, you can `use blood::ai::*;` in your code.
```

> *Citation*: AI‑skills repository is hosted under the main Blood GitHub repo: `<https://github.com/blood-lang/blood/tree/main/ai>`.

---

## 4.  Quick Reference Commands

| Command | What it does |
|---------|--------------|
| `blood --help` | Show compiler options |
| `blood build` | Compile to native binary (default) |
| `blood build --target wasm` | Compile to WebAssembly |
| `blood repl` | Start an interactive REPL |
| `blood test` | Run unit tests in the current package |
| `blood fmt` | Format source files (`clang-format`‑style) |

---

## 5.  Resources & Community

- **Docs** – <https://blood-lang.org/docs> (Tutorials, language reference, and API docs).
- **Tutorials** – <https://blood-lang.org/tutorials> – step‑by‑step guides.
- **Community Forum** – <https://forum.blood-lang.org> – ask questions, report bugs, discuss features.
- **GitHub Discussions** – <https://github.com/blood-lang/blood/discussions> – active dev chat.

> *Citations*
> [1] Official website – description, docs, and community forum.
> [2] GitHub repository – compiler source, examples, and CI pipelines.
