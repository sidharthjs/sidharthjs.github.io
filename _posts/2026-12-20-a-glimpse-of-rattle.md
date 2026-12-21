---
title: "A Glimpse of Rattle"
date: 2026-12-20 00:00:00 +0530
categories: [Programming Languages, Rattle]
tags: [rattle, formal-verification, lean, contracts, proofs, programming-languages]
description: "Trying Anthropic's Rattle: what proof contracts are, a divide function proved in Lean and in Rattle, and what a verified build really costs."
image:
  path: /assets/img/posts/a-glimpse-of-rattle-cover-hd.png
  alt: The title A Glimpse of Rattle above a divide function with its requires and ensures contract, marked as proved
---

I tried Anthropic's newly released language, **Rattle**. It looks like Rust, but its compiler is also a proof checker: a normal build doesn't finish until it has proved that your code does what you said it would, all the way down to the machine code.

I wanted to see what that means in practice, so I took the smallest example I could think of, dividing two numbers, and pushed it through.

---

## Getting Rattle Running

Rattle currently runs only on **x86-64 Linux**, and there is no official download. The [README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) says building it from source takes four to six hours on a 12-core machine with 32 GiB of memory. I used a prebuilt compiler from [Decryptu/rattle-prebuilt](https://github.com/Decryptu/rattle-prebuilt) instead. It is a **third-party** build, not an official Anthropic release, so use it with caution.

My first program was a plain divide, in Rattle's Rust dialect:

```rust
#![dialect(Rust)]

fn divide(a: u32, b: u32) -> u32 {
    a / b
}

fn main() {
    println!("20 / 5 = {}", divide(20, 5));
    println!("17 / 3 = {}", divide(17, 3));
}
```

`#![dialect(Rust)]` makes the file ordinary Rust. I built it with `--unproved`, the quickest way to get something running (the `...` stands for the paths to the prebuilt standard library):

```text
$ rattle build --unproved --crate-name divide --output divide ... divide=divide.rt,core,std
note: this build checks no proof, so no theorem covers it

$ ./divide
20 / 5 = 4
17 / 3 = 5
```

The build took a tenth of a second. When I changed a call to `divide(17, 0)`, it compiled just as happily and crashed at runtime, much like Rust:

```text
panicked at divide.rt:4:5:
attempt to divide by zero
```

That note kept bothering me. If a build can be *unproved*, what does a normal build prove?

---

## What a Normal Build Proves

A Rattle function can carry a **contract**: `requires` says what must be true before it is called, and `ensures` says what will be true after it returns. A normal build turns contracts into **proof obligations**, statements that must be proved before the build succeeds. Operators create obligations too, even with no contract: `a / b` needs `b` to be nonzero, and `a + b` must not overflow.

A built-in tactic proves the simple obligations automatically. The rest need a proof written by hand in **AnTT**, Rattle's proof language. `--unproved` skips all of it.

This is **formal verification**: stating precisely what a program should do and proving that it does, for every input. The idea is old. Proof assistants like **Agda** (late 1990s) and **Lean** (2013) let you write a statement and a proof, and check every step. Lean was the one I could read, so I tried divide there first.

---

## Division in Lean

Here is divide the way I would normally write it, in Go:

```go
func Divide(a, b uint32) (uint32, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

And in Lean, with `Option` in place of the error. `Nat` is the natural numbers, with no upper limit, and an `Option Nat` is either `some n` or `none`:

```lean
def safeDivide (a b : Nat) : Option Nat :=
  if b = 0 then none else some (a / b)

#eval safeDivide 10 2  -- some 5
#eval safeDivide 10 0  -- none
```

Instead of writing tests, you state facts about the function and prove them:

```lean
theorem divide_by_zero (a : Nat) :
    safeDivide a 0 = none := by
  simp [safeDivide]

theorem divide_nonzero (a b : Nat) (h : b ≠ 0) :
    safeDivide a b = some (a / b) := by
  simp [safeDivide, h]

theorem division_reconstruction (a b : Nat) :
    b * (a / b) + a % b = a :=
  Nat.div_add_mod a b
```

`by simp [safeDivide]` tells Lean's simplifier to unfold `safeDivide` and rewrite until the statement is obviously true. `(h : b ≠ 0)` is an assumption that the denominator isn't zero, which `simp` uses to pick the `else` branch. The last theorem is already in Lean's library as `Nat.div_add_mod`. It even holds for `b = 0`, because Lean defines `a / 0 = 0` and `a % 0 = a`.

These three theorems cover every pair of inputs, which no test suite can do. But they are about a Lean function. The code we deploy is written in Go, Rust or Java, so to use Lean you first rewrite your logic in Lean, and the proof covers the rewrite, not the code in production. Tools like Gobra for Go and Verus for Rust verify existing code from the outside. Rattle builds verification into the language, so the proof is about the code that ships.

---

## Division in Rattle

Without a contract, divide in Rattle is plain Rust:

```rust
fn safe_divide(a: u32, b: u32) -> Option<u32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}
```

This already proves something. When I deleted the `if` and wrote just `a / b`, the build failed with the counterexample `b = 0`. A plain `a + b` on `u32` failed too, which surprised me more. Rattle has no runtime overflow checks, so it makes you prove there is no overflow instead.

That proves the code is safe, but not what its result means. For that you add a contract:

```rust
#![targets("x86_64-linux")]

#[total]
pub fn divide(a: u32, b: u32) -> u32
    requires { 0 < b }
    ensures { (b * result + a % b ≡ a) × (a % b < b) }
{
    a / b
}

#[unconfined]
fn main() {
    println!("20 / 5 = {}", divide(20, 5));
    println!("17 / 3 = {}", divide(17, 3));
}
```

- `result` is the return value. Inside a clause, `≡` is equality and `×` is "and". My first draft used `&&`, as in Rust, but clauses are written in AnTT, not Rattle, and they never run.
- `#[total]` promises that `divide` never panics and always returns.
- `#[unconfined]` lets `main` print. A `main` like this can't have an `ensures`, so the contract lives on `divide`.
- `#![targets("x86_64-linux")]` saves the verifier from proving things for 32-bit machines too.

The `ensures` clause is the definition of division: multiply the quotient back by `b`, add the remainder, and you get `a`, with a remainder smaller than `b`. It is the same fact as `division_reconstruction` in Lean, but here it is part of the function's signature. I avoided `ensures { result ≡ a / b }`. It would prove easily, but it only checks division against itself.

The compiler doesn't try inputs. It treats `a` and `b` as **symbolic values**, any `u32` and any `u32` above zero, and proves the clause for all of them at once. In Hoare logic notation, the classic way to write this:

```text
{ b ≠ 0 }   result := a / b   { b * result + a % b = a  ∧  a % b < b }
```

The contract creates two obligations. The body must satisfy `ensures` whenever `0 < b`, and every caller must prove `0 < b`.

### Building it

The crate also needs a `BUILD.bazel` file and a one-line proof file that selects the default tactic:

```antt
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

I wrote the code and the contract, but not the proof. Rattle's default tactic, a program that searches for proofs, found one for every obligation on its own:

```text
$ bazel build //:divide
INFO: Build completed successfully

$ ./bazel-bin/divide
20 / 5 = 4
17 / 3 = 5
```

### Breaking it on purpose

A passing build only means something if a wrong program fails, so I broke it twice. First, I changed the body from `a / b` to `a % b`:

```text
error: `divide` has goals that its tactic doesn't prove
    goal returns, line 8 : ⟦(b * result + a % b ≡ a) × (a % b < b)⟧
      -- The hypotheses hold, and the goal fails, ...
      -- `known.args.b` = `1`, `known.args.a` = `1`
```

With `a = 1` and `b = 1`, the remainder is `0`, and `1 * 0 + 0` is not `1`. Nobody wrote that test case. The verifier found it.

Second, I put the body back and changed a call to `divide(17, 0)`:

```text
error: `main` has goals that its tactic doesn't prove
    goal println!divide-2-requires, line 14 : ⟦0 < b⟧ where b = 0
```

The error is in `main`, not `divide`: the caller broke the precondition, so the caller is blamed. The unproved build compiled this same call and crashed at runtime. Here, the program never gets built.

---

## What Happens at Runtime

My first guess was that `ensures` is a runtime assertion, like `assert!`. It isn't. It is proved during the build, and nothing is compiled into the binary. At runtime, `divide` is just `a / b`, while the Go version checks `b == 0` on every call.

The check doesn't disappear, though. It moves to the caller, and only where it's needed:

```rust
#[unconfined]
fn average(total: u32, count: u32) {
    if count == 0 {
        println!("no items");
    } else {
        // proved: the `if` rules out count = 0
        println!("average = {}", divide(total, count));
    }
}

#[unconfined]
fn main() {
    println!("17 / 3 = {}", divide(17, 3)); // proved: 3 is not 0, no check needed
    average(20, 4);
    average(20, 0);
}
```

This builds and prints `17 / 3 = 5`, `average = 5` and `no items`. Without the `count == 0` check, the build fails on the call in `average`.

---

## What the Build Costs

My first verified build took **16 minutes** on a 12-core machine, and almost none of that was my code. A verified program can only depend on verified libraries, so Rattle first proved `core` and `std`, its standard library. `core` alone took about 7½ minutes.

I assumed every build would cost that much. It doesn't, because Bazel caches the library proofs for the project:

| Build | Time |
|---|---|
| First build, proving `core` and `std` too | ~16 minutes |
| Rebuild with no changes | ~2 seconds |
| Small edit, re-proving `divide` and `main` | ~10 seconds |
| Wrong body, rejected with a counterexample | ~5 seconds |

Ten seconds for two functions is still slow next to `go build`, and it grows with more code and harder proofs. While iterating, `--unproved` skips the proofs, and `bazel run //:divide.dev` rechecks only what changed but gives no final verdict.

---

## What a Proof Doesn't Cover

A proof shows that the code matches its contract, not that the contract is right.

It also rests on parts that are trusted rather than proved. Rattle's proofs are about the compiler's intermediate representation, and a verified backend carries them down to the machine code. But the front end that produces that representation is trusted, and so are the proof checker and the models of x86 and Linux. The front end is even known to silently miscompile some programs, and the proof then describes the miscompiled version, not the source as you read it. The [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md) lists all of this.

---

## Can Proofs Replace Unit Tests?

Some of them. A test like `divide(17, 3) == 5` adds nothing once the contract is proved for every input with `b > 0`, and neither do tests that only check for overflow, division by zero or bad indexes. What proofs can't replace:

- a few example tests, to check that the contract says what you meant,
- tests for anything no `ensures` covers, like what `main` and `average` print,
- integration tests for databases, networks and the trusted parts above,
- performance tests.

---

## Where I Landed

For divide, the proof was the easy part: the tactic did all of it. The hard parts were writing a contract that actually says something, and waiting 16 minutes for the first build.

What interests me is the harder code, where the tactic gets stuck and someone has to write the proof by hand. That someone could be an AI agent, and you wouldn't have to trust the agent, only the checker. The human's job would be getting the specification right.

Rattle is a research preview and not meant for production. You can find it on [GitHub](https://github.com/anthropics/rattle).
