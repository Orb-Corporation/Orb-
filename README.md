# Orb!

**A small, statically typed systems programming language focused on native performance and simplicity.**

Orb! compiles `.orb` source files to x86-64 executables. Its Linux runtime and standard library are written in Orb! and use direct system calls—without a virtual machine, garbage collector, or libc. A Linux Hello World binary is approximately 10 KB.

> Orb! is an independent language project by Orb Technologies.

## Example

```orb
fn main() {
    x := 10;
    y := 20;
    println(x + y);
}
```

## Features

- Static typing with local type inference
- Functions, modules, structs, enums, arrays, slices, and pointers
- Generic functions and generic structs
- Explicit memory allocation and release; no garbage collector
- Error handling with `T!`, `fail`, `try`, and `catch`
- Compiler pipeline with an intermediate representation and optimisation passes
- Built-in standard modules, including `math`, `strings`, `io`, `vec`, and `json`
- CLI tools, regression tests, a differential fuzzer, and a VS Code extension
- WebAssembly output with a browser runtime for Orb!-powered web applications

See the [language reference](docs/LANGUAGE.md) and [standard library reference](docs/STDLIB.md) for details.

## Install

**Linux / macOS**
```sh
curl -fsSL https://raw.githubusercontent.com/Orb-Corporation/Orb-/main/install.sh | sh
```

**Windows PowerShell**
```powershell
irm https://raw.githubusercontent.com/Orb-Corporation/Orb-/main/install.ps1 | iex
```

The installer downloads the matching compiler release and offers optional components such as the VS Code extension, examples, offline documentation, and contributor sources.

See the [installation guide](docs/INSTALLATION.md).

## Build from source

Requirements: a C compiler and the platform's assembler/linker (GNU binutils on Linux, Xcode Command Line Tools on macOS, or MinGW-w64 on Windows).

```sh
make
make test
orb run examples/hello.orb
orb build examples/primes.orb -o primes
./primes
orb check examples/bank.orb
orb doctor
```

To install the compiler locally on Linux:

```sh
sudo make install
```

## CLI

| Command | Description |
| --- | --- |
| `orb build file.orb [-o output]` | Compile an executable |
| `orb run file.orb [args...]` | Compile and run a program |
| `orb check file.orb` | Parse and type-check without compiling |
| `orb new name` | Create a project |
| `orb pkg ...` | Manage public GitHub source-module dependencies |
| `orb doctor` | Check the compiler and system toolchain |
| `orb version` | Print the compiler version |

Useful options: `--target linux|macos|windows`, `--unchecked`, `--no-opt`, `-S`, `--emit-ir`, and `--std <dir>`.

See [CLI and installation details](docs/INSTALLATION.md) and [platform notes](docs/PLATFORMS.md).

## Platforms

| Target | Status |
| --- | --- |
| Linux x86-64 | Supported and tested |
| Windows | WSL2 supported; native executable target experimental |
| macOS x86-64 | Experimental; Apple Silicon uses Rosetta 2 |

Experimental Windows and macOS code-generation targets have been checked for assembly generation but have **not been run on native Windows or macOS hardware**. A native ARM64 backend is not available.

## WebAssembly

Orb! can compile web applications to WebAssembly. The built-in `use web;` module provides browser integration without a separate npm package or runtime download.

```sh
orb build app.orb --target wasm -o app.wasm
```

The compiler also emits `app.wasm.js`, the browser bridge. Add it to your HTML as a module script:

```html
<script type="module" src="./app.wasm.js"></script>
```

Read the [Web guide](docs/WEB.md) and explore [browser examples](examples/web/).

## Performance

Benchmarks are available in `bench/`. Run `make bench` to build and compare Orb! programs with GCC at `-O0` and `-O2`.

On the project's development machine, Orb! performs around GCC `-O0` levels on the tested workloads and is slower than GCC `-O2`. Results vary by workload and machine; Orb! does **not** claim to outperform optimised GCC.

## Current limitations

- Code-generation targets are x86-64; no native ARM64 backend
- The optimiser is basic; no inlining, loop optimisation, or vectorisation
- No debug information or incremental compilation
- Floating-point support is `f64` only
- Integer overflow wraps; some invalid pointer and memory operations have undefined behaviour
- Strings are immutable byte slices without Unicode-aware operations
- No closures, interfaces, operator overloading, threads, or multiple return values
- Package dependencies are public GitHub source modules and are not resolved transitively

See [architecture and design](docs/ARCHITECTURE.md) for compiler internals and design decisions.

## Editors

The [VS Code extension](docs/VSCODE.md) provides syntax highlighting, snippets, Run / Build / Check commands, compiler diagnostics, and editor assistance.

Build the extension with:

```sh
make vsix
```

## Repository

```
src/          Compiler implementation (C11)
std/          Orb! standard library
examples/     Example programs
examples/web/ WebAssembly browser examples
tests/        Regression tests and fuzzer
bench/        Performance benchmarks
docs/         Language, platform, and architecture documentation
web/          Browser runtime
tools/        Build, test, and installer utilities
```

## Contributing

Issues and pull requests are welcome. Please include a minimal reproduction for bug reports and run `make test` before submitting changes.

© Orb Technologies
