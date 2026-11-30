title=sjq
tags=tool, json
summary=Fast JSON processing from the command line with simdjson.
~~~~~~

[Source](https://github.com/simdjson/sjq)

A fast, jq-compatible command-line JSON processor built on [simdjson](https://github.com/simdjson/simdjson).

```
sjq '.statuses[] | {id, name: .user.name}' twitter.json
```

sjq reads the [jq language](https://jqlang.org/manual/): the filters you write for jq work with sjq, and on large inputs they run ten to forty times faster on one thread, and up to 240 times faster with `-P` (several threads) on large newline-delimited files. Documentation: **[https://simdjson.github.io/sjq/](https://simdjson.github.io/sjq/)**

## Install

Linux and macOS:

```
curl -fsSL https://raw.githubusercontent.com/simdjson/sjq/main/install.sh | sh
```

Windows (PowerShell):

```
irm https://raw.githubusercontent.com/simdjson/sjq/main/install.ps1 | iex
```

With a package manager:

```
brew install simdjson/tap/sjq                          # Homebrew (macOS, Linux)
scoop bucket add sjq https://github.com/simdjson/sjq   # Scoop (Windows)
scoop install sjq/sjq
```

The scripts download the binary for your system from the latest [release](https://github.com/simdjson/sjq/releases) and check its SHA-256 checksum. The Linux binaries are static (x86-64 and ARM64), the macOS binary is universal, and Windows has x64 and ARM64 builds. One binary per system is enough: simdjson picks the fastest code for the processor at run time.

