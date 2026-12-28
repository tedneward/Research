title=Nax
tags=language, native
summary=A general-purpose system programming language and compiler, designed to build high-performance, safe, and reliable cross-platform software in a concise and elegant way utilizing two run modes: one with GC and coroutines, the other without.
~~~~~~

[Website](https://naxlang.org/) | [Source](https://github.com/naxlang/nax) | [Syntax](https://naxlang.org/docs/syntax)

A general-purpose system programming language and compiler, designed to build high-performance, safe and reliable, and cross-platform software in a concise and elegant way.

## Features

-   Lightweight, concise, and consistent syntax design, easy to master and get started quickly
-   Strong type system, static analysis and compilation, memory safety, and errors as values with errdef and catch, making it easy to write secure and reliable software
-   Built-in concurrency primitives: go/future/channel/select
-   Comprehensive type system supporting generics, enum, tagged union, interface, nullable(?), errable(!)
-   Compiles directly to machine code for the target platform, does not rely on LLVM, and supports cross-compilation.
-   Simple deployment and efficient compilation with bundled target sysroots and statically linked third-party runtimes
-   High-performance C FFI implementation with zero-overhead calls to C standard library functions
-   High-performance GC implementation with very short STW (Stop The World)
-   Two run modes chosen by file suffix: `.n` files run with a GC, `.x` files run without GC or runtime and manage memory through allocators
-   High-performance memory allocator implementation, referencing tcmalloc
-   High-performance shared-stack coroutine implementation, capable of millions of coroutine switches per second
-   High-performance IO based on libuv implementation
-   High-performance runtime and compiler based on pure C implementation
-   Built-in data structures vec/string/map/set/tup and common standard library implementations
-   Test as a first-class citizen, write test directly in source files
-   Centralized package management system npkg
-   Editor LSP support

## Overview

> nax was formerly known as nature and has been renamed to nax.

The nax programming language has reached an early usable version, and its core syntax features are now in place. The GC-free run mode for `.x` files is available as a first version. Key features still to be completed include LLM coding adaptation, the C target and the WASM 3.0 target.

The current version supports compilation for the following targets: linux_amd64, linux_arm64, linux_riscv64, darwin_amd64, darwin_arm64, and windows_amd64.

Nax includes a set of test cases and standard libraries to test the usability of basic functionality and syntax, includes a set of small to medium-sized projects to test overall usability, but has not yet been tested in large-scale projects.

## Design Philosophy

The Nax programming language is a lightweight, simple, and easy-to-learn programming language that references golang in terms of design philosophy and runtime architecture.

Nax focuses on memory safety in its syntax design, has comprehensive type system support and convenient error handling methods, uses files, or directories declared with `mod`, as module units, and adopts a centralized package management approach based on package.toml.

Nax natively supports concurrency primitive go+select+channel, which has excellent concurrency performance in highly concurrent IO applications. Performance will be further improved when the official version is released.

Nax has a self-developed compiler, assembler, and built-in ELF, Mach-O, and COFF/PE linkers, making Nax more flexible and controllable without requiring LLVM or a host linker on the ordinary build path. The source code is simple without complex third-party dependencies, making it easy to participate in contributions and perform highly customized optimizations according to language and technology development.

Benefiting from simple syntax design, automated memory management, compile-time static analysis and other features, it brings extremely low coding burden, making the Nax programming language very suitable for AI coding and programming beginners.

As a general-purpose programming language, based on existing language features and standard library implementations, Nax can be used in various fields such as web development, command-line programs, databases, network middleware, container systems, IoT devices, programming education, operating systems, game engines and game development.

## Install

Download and extract the nax installer from [releases](https://github.com/naxlang/nax/releases) (note the correct permissions). Move the extracted nax folder to `/usr/local/` and add the `/usr/local/nax/bin` directory to the system environment variable.

> If you need to install into another directory you need to manually set the NAX_ROOT environment variable to the corresponding directory

Run the `nax -v` command to check the version, and run the `nax -h` command to check the help

    > nax -v
    nax vx.x.x - release build 1970-01-01

create a `main.n` file

    import fmt   
        
    fn main() {   
        fmt.printf('hello nax')
    }   

compile and execute

    > nax build main.n && ./main   
    hello nax 

Cross-compile a Windows x64 console executable from a supported host:

    nax build --target windows_amd64 main.n

This produces `main.exe` using Nax's built-in COFF/PE linker and bundled Windows sysroot. Clang, LLD, MSVC, the Windows SDK, MinGW, and Zig are not required on the final-user build path.

## Run modes

Nax has two run modes, chosen by the file suffix. `.n` files run with a GC, and the whole runtime is scheduled through coroutines, which suits most applications. `.x` files run without a GC or coroutines, and memory is managed by hand, which suits performance-critical applications.

`.n` and `.x` can import each other. `.n` calls `.x` functions directly, while `.x` can only call `.n` through `go`, which starts a coroutine. The future that `go` returns carries the result back to the `.x` code.

    // util.n
    pub fn sum(int n):int {
        int total = 0
        for int i = 1; i <= n; i += 1 {
            total += i
        }
        return total
    }

    // main.x
    import 'util.n'

    fn main() {
        var fu = go util.sum(100)
        var total = fu.await() catch e {
            -1
        }
        fu.deinit() // a future in .x is freed by hand
        println(total) // 5050
    }

Built-in cross-platform `asm` and `inst` custom assembly instructions. The commonly used asm instructions are all built in and can be used directly.

    // main.x
    #target amd64
    inst ROR {
        (amd64.RAX x, imm n):(amd64.RAX r) -> {
            return [0x48, 0xc1, 0xc8, n.val as u8]
        }
        (amd64.RAX x, amd64.RCX n):(amd64.RAX r) -> {
            return [0x48, 0xd3, 0xc8]
        }
    }

    asm rotate(u64 x, u64 n):u64 {
        a = ROR x, n // the count in a register
        b = ROR a, 8 // the count as an immediate
        RET b
    }

    fn main() {
        println(rotate(65536, 4))
    }

