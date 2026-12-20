---
title: "A Glimpse of Rattle"
date: 2026-12-20 00:00:00 +0530
categories: [Programming Languages, Rattle]
tags: [rattle, rust, go, formal-verification, programming-languages]
description: "A first look at Anthropic's Rattle: platform support, installation paths, syntax beside Rust and Go, and proof contracts."
---

Rattle is new enough that trying it is part of the story.

I wanted to see what Anthropic's Rust-like language actually feels like: where it runs, what it takes to get a compiler, and how familiar programs look beside Rust and Go. This is a first look, not a recommendation to move a production project to it.

Rattle is a research preview. Its central idea is to pair systems programming with contracts and proofs, written in a companion proof assistant called AnTT. The compiler can check claims about a program as it builds it. That idea sounds ambitious; the first question for a curious developer is much more practical: can I get it running?

## Where Rattle runs

The current supported target is **x86-64 Linux**. The project does not currently support native macOS, Windows, or ARM Linux targets. Its getting-started requirements include AVX2, 16 GiB of RAM, network access, GCC, and about 10 GB of disk space. The official README lists more requirements for the full source bootstrap. [Rattle README](https://github.com/anthropics/rattle/blob/main/rattle/README.md)

This means an Intel Mac is not enough by itself: the operating system still needs to be Linux. Running an x86-64 Linux environment in a virtual machine may be an option, but Rattle's stated target remains Linux on x86-64.

## Getting a compiler

There are two routes: build the compiler from source, or use an unofficial prebuilt binary.

### Official source build

The official route needs Rust's `rustup`, Bazelisk available as `bazel`, Bash 4.4 or later, GNU command-line tools, and the repository's `x86-model` folder. The bootstrap builds AnTT, uses it to build an initial compiler, then has Rattle rebuild itself. Anthropic estimates four to six hours and 32 GiB of memory for this process. The output compiler is `rattle/build/rattle`. [Official build instructions](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source)

The commands from a fresh clone are:

```sh
git clone https://github.com/anthropics/rattle.git
cd rattle/rattle
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh
```

### Unofficial prebuilt route

I used a community-built binary to avoid the long bootstrap. It is **not an Anthropic release**. The package says it was built from upstream commit `3237c1496`; its README publishes hashes for both the archive and compiler. Check those against the release before extracting or running anything. [Prebuilt project and checksums](https://github.com/Decryptu/rattle-prebuilt)

On x86-64 Linux, the download and archive check look like this:

```sh
git clone https://github.com/Decryptu/rattle-prebuilt.git
cd rattle-prebuilt
curl -fLO https://github.com/Decryptu/rattle-prebuilt/releases/latest/download/rattle-bootstrapped.tar.zst

echo '90d6f508b55c08c34d7ed2f948891975eb593b5cfc6d047a7a9200d4191fb03c  rattle-bootstrapped.tar.zst' \
  | sha256sum -c -
tar --zstd -xf rattle-bootstrapped.tar.zst
echo 'f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle' \
  | sha256sum -c -
```

The compiler is inside the extracted source tree at `rattle/rattle/build/rattle`. To use the rest of the repository's Bazel workflow, install Bazelisk so the command is available as `bazel`, then build the standard library interfaces from that inner `rattle` directory:

```sh
cd rattle/rattle
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
```

My system was Linux x86-64, so it matched the target. I chose the prebuilt route because my machine reported 30 GiB of memory, just below the full bootstrap's listed 32 GiB. After getting Bazelisk installed, the standard-library build completed and I compiled a small Fibonacci program. I used `--unproved` for that program, though, so this only showed that the compiler ran; it did not exercise Rattle's proof checking.

## Familiar syntax: Hello, world

These examples use Rattle’s Rust dialect. For this small subset, the source syntax can be identical to Rust; that does not mean every Rust program works unchanged in Rattle. The file-level dialect selector is omitted from these snippets to keep the comparisons focused.

```
fn main() {
    println!("Hello, world!");
}
```

```rust
fn main() {
    println!("Hello, world!");
}
```

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```

The Rattle version is intentionally ordinary-looking. The differences become clearer when we compare a few more small tasks.

## A few snippets side by side

### Add the numbers from 1 through `n`

```
fn sum_to(n: u32) -> u32 {
    let mut total = 0;
    for value in 1..=n {
        total += value;
    }
    total
}
```

```rust
fn sum_to(n: u32) -> u32 {
    let mut total = 0;
    for value in 1..=n {
        total += value;
    }
    total
}
```

```go
func sumTo(n uint32) uint32 {
    var total uint32
    for value := uint32(1); value <= n; value++ {
        total += value
    }
    return total
}
```

Rattle and Rust are almost identical here. Go uses `var`, a three-part `for` loop, and an explicit `return`.

### A rectangle with an area method

```
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}
```

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}
```

```go
type Rectangle struct {
    Width  uint32
    Height uint32
}

func (r Rectangle) Area() uint32 {
    return r.Width * r.Height
}
```

Rust and Rattle put methods in an `impl` block. Go attaches a method to a receiver. The examples use unsigned 32-bit dimensions in all three languages.

### Find the first even number

```
fn first_even(values: &[u32]) -> Option<u32> {
    for &value in values {
        if value % 2 == 0 {
            return Some(value);
        }
    }
    None
}
```

```rust
fn first_even(values: &[u32]) -> Option<u32> {
    for &value in values {
        if value % 2 == 0 {
            return Some(value);
        }
    }
    None
}
```

```go
func firstEven(values []uint32) (uint32, bool) {
    for _, value := range values {
        if value%2 == 0 {
            return value, true
        }
    }
    return 0, false
}
```

This example shows a visible API difference: Rattle and Rust return an `Option`, while the Go version returns a value and a boolean. The basic search logic is otherwise easy to recognize.

## The Rattle-specific part: contracts

The syntax above mostly shows how Rattle resembles Rust. A contract shows what Rattle adds. Here is the contract for appending an item to a vector, from the language guide:

```
pub fn push(&mut self, value: T)
    ensures { self.new ≡ self.old ++ [ value ] }
```

It says that after `push` returns, the vector's new contents equal its old contents with `value` appended. The compiler turns that claim into proof obligations. `self.old` and `self.new` refer to the value before and after the mutable borrow, and `≡` expresses equality in the logic. [Rattle guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)

A normal Rust-style implementation can be easy to read. The contract is where we begin to see the proof language involved in checking what that implementation promises.

## Fibonacci as a first experiment

I used Fibonacci as my first small program. The loop is ordinary Rust-dialect code:

```
const TERMS: usize = 20;

fn main() {
    let mut previous = 0u64;
    let mut current = 1u64;

    for index in 0..TERMS {
        println!("F({index}) = {previous}");
        let next = previous + current;
        previous = current;
        current = next;
    }
}
```

It printed `F(0)` through `F(19)` on my machine. I built it with `rattle build --unproved`, which explicitly skips proof checking. So my first run is a glimpse of the syntax and toolchain, not evidence that this particular program's behavior was formally verified. [Rattle's unproved build notes](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-without-proofs)

## First impressions

Rattle feels approachable if you already know Rust: the Rust dialect lets basic examples look familiar, and the contracts hint at a more ambitious way to describe program behavior. The practical setup is much rougher than opening a mainstream toolchain and compiling a hello-world file. The supported target is narrow, the source bootstrap is substantial, and the package-management story is still tied to Bazel.

That makes Rattle interesting to explore and easy to misunderstand. A successful unproved build is a useful first step, but proof checking is the feature that makes the language distinct. I have only taken a first look; the next step is to try a tiny program with a real contract and see what it takes to discharge its proof obligations.

Rattle is marked as a research preview and is not security-audited. Its maintainers explicitly say not to use it for production. Treat this as an experiment and consult the [official repository](https://github.com/anthropics/rattle) for current status and limitations.
