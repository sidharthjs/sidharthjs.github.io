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

I tried Anthropic's newly released language, **Rattle**. It is an experimental, Rust-like programming language with an unusual goal: not just to compile your code, but to *prove* that it is correct, all the way down to the machine instructions the CPU runs.

As more and more code gets written by AI, a guarantee like that starts to sound less like a luxury and more like a necessity. You can't review everything an agent writes, but you could check a proof.

That promise raises obvious questions. What does it mean to prove code correct? Who writes the proof? And how is that different from a good test suite?

This post is my attempt to answer those with the smallest example I could think of: dividing two numbers.

**TL;DR**

- **Rattle** is Anthropic's experimental, Rust-like language that *proves* code correct at build time. It runs only on x86-64 Linux, and there's no official download yet.
- You write a contract (`requires` for what callers must guarantee, `ensures` for what the function promises), and the build proves it holds for **every possible input**, not just the ones you tested.
- Even with no contract, every `a / b`, `a + b` and `v[i]` has to be proved safe: no division by zero, no overflow, no out-of-bounds index. Otherwise the build fails and shows an input that breaks it.
- Proofs cost nothing at runtime. No checks are compiled in, and a check the caller actually needs (like an input that could be zero) moves to the caller.
- The cost moves to the build. My first verified build took **~16 minutes**, while small edits took ~10 seconds. `--unproved` skips the proofs while you iterate.
- A proof only shows that code matches its spec. A wrong spec still passes, so you still need a few tests, plus integration tests.

---

## Getting Rattle Running

The first hurdle is getting a compiler. Rattle currently runs only on **x86-64 Linux**, and there is no official download. The official route is to build the compiler from source, which the [README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) estimates at four to six hours on a 12-core machine with 32 GiB of memory.

I didn't want to wait that long just to try it, so I used a prebuilt compiler from [Decryptu/rattle-prebuilt](https://github.com/Decryptu/rattle-prebuilt) instead. It is a **third-party** build, not an official Anthropic release, so use it with caution.

With a compiler in hand, I wrote the simplest divide function I could, in Rattle's Rust dialect:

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

`#![dialect(Rust)]` tells Rattle to treat the file as ordinary Rust, so this is exactly what you would write in Rust. I built it with `--unproved`, the quickest way to get something running:

```text
$ rattle build --unproved --crate-name divide --output divide ... divide=divide.rt,core,std
note: this build checks no proof, so no theorem covers it

$ ./divide
20 / 5 = 4
17 / 3 = 5
```

The `...` stands for the paths to Rattle's prebuilt standard library. The build took about a tenth of a second.

It also behaves much like Rust. When I changed a call to `divide(17, 0)`, it compiled just fine and crashed at runtime:

```text
panicked at divide.rt:4:5:
attempt to divide by zero
```

It worked, but the note and the flag kept bothering me. If a build can be *unproved*, then a normal build must be proving something. What exactly?

---

## What a Normal Build Proves

The answer is **contracts**. Rattle code looks like Rust, but a function can also carry a contract:

- `requires` states what must be true *before* the function is called.
- `ensures` states what will be true *after* it returns.

A normal build turns those contracts into **proof obligations**: statements that must be proved before the build succeeds. Operators like `/` and `+` create obligations too, even with no contract: the divisor must not be zero, and the sum must not overflow.

The toolchain can discharge simple obligations automatically. The rest need a proof written in **AnTT**, Rattle's companion proof assistant.

This idea has a name: **formal verification**. Instead of testing a program on some examples, you state precisely what it should do and mathematically prove that it does, for every possible input. Rattle's twist is that the proof is part of the build.

`--unproved` skips that step. The program still compiles and runs, but a successful build says nothing about whether the obligations hold. It is a development shortcut, not a weaker kind of proof.

So yes, you can hand proofs to the compiler. But I had never heard of AnTT, and I had no idea what a proof *about code* even looks like. So I stepped back to see where this idea comes from.

---

## Proof Assistants Are Not New

Formal verification is not new, and neither are the tools for it. AnTT is a new member of an old family. Languages built for machine-checked proofs, called **proof assistants** or **interactive theorem provers**, have existed for decades.

- **Agda** comes from Chalmers University in Sweden. Its first version dates back to the late 1990s, and the current Agda 2 has been around since 2007. It is a functional language where types are expressive enough to state mathematical facts.
- **Lean** was started by Leonardo de Moura at Microsoft Research in 2013. Its current version, Lean 4, is also a general-purpose programming language. Mathematicians use it heavily through **Mathlib**, a large community library of formalised mathematics.

In both, you write a statement, write a proof, and the tool checks every step. If the proof has a gap, it is rejected.

What is new in Rattle is not the idea of proving things. It is putting that machinery next to a Rust-like systems language, so the proofs are about the code that actually ships.

To see what such a proof looks like before tackling Rattle's own syntax, I tried the divide example in Lean first. It was the easiest of these for me to read.

---

## Division in Lean

Lean is both a programming language and a theorem prover: you write a function and the claims about it in the same file, and the same tool checks both.

Here is the function I wanted to reason about, written in Go:

```go
func Divide(a, b uint32) (uint32, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

The same idea in Lean, using `Option` instead of an error:

```lean
def safeDivide (a b : Nat) : Option Nat :=
  if b = 0 then none else some (a / b)

#eval safeDivide 10 2  -- some 5
#eval safeDivide 10 0  -- none
```

If you have never seen Lean before:

- `def` defines a function. `safeDivide` takes `a` and `b` and returns an `Option Nat`.
- `Nat` is the type of **natural numbers**: `0, 1, 2, 3, ...`. There are no negative numbers, and no upper limit.
- `a b : Nat` means "`a` and `b` have type `Nat`". The type after the last `:` is the return type.
- `Option Nat` means "either a `Nat` or nothing". `some 5` holds a value, and `none` holds nothing. It plays the same role as Go's `error` return: the caller has to handle the case where there is no answer.
- `#eval` runs an expression and shows the result in your editor. It is Lean's quick way to try things out, like a REPL.
- `--` starts a comment. Here it shows the output.

One small difference: Go's `uint32` stops at about four billion, while Lean's `Nat` has no upper limit. For division, which never makes a number bigger, that doesn't change anything.

Now the interesting part. Instead of writing test cases, we can state facts about `safeDivide` and prove them.

A zero divisor always gives `none`:

```lean
theorem divide_by_zero (a : Nat) :
    safeDivide a 0 = none := by
  simp [safeDivide]
```

Reading it piece by piece:

- `theorem divide_by_zero (a : Nat)` names the theorem and says it holds for any natural number `a`.
- `safeDivide a 0 = none` is the statement being proved.
- `:=` is followed by the proof.
- `by` switches into **tactic mode**. Instead of writing the proof out in full, you give Lean a sequence of steps, called tactics, and it builds the proof from them.
- `simp` is the **simplifier**, one of the most common tactics. It rewrites the goal using known facts until it becomes obviously true. `simp [safeDivide]` also tells it to unfold the definition of `safeDivide`, so the goal becomes `(if 0 = 0 then none else some (a / 0)) = none`, which it can see is true.

If any step fails, Lean shows an error on that line, just like a type error.

A nonzero divisor always gives the quotient:

```lean
theorem divide_nonzero (a b : Nat) (h : b ≠ 0) :
    safeDivide a b = some (a / b) := by
  simp [safeDivide, h]
```

`(h : b ≠ 0)` is an assumption: the denominator `b` is not zero. It gives that fact the name `h`, so the proof can refer to it. Passing `h` to `simp` tells it the `if b = 0` check is false, so `safeDivide` takes the `else` branch and returns `some (a / b)`.

And the quotient and remainder always rebuild the original number:

```lean
theorem division_reconstruction (a b : Nat) :
    b * (a / b) + a % b = a :=
  Nat.div_add_mod a b
```

This one has no `by`. Lean's standard library already contains this fact as `Nat.div_add_mod`, so the proof just points to it.

That last one surprised me: it does not need `b ≠ 0`. Lean defines `a / 0 = 0` and `a % 0 = a`, so the equation still holds. A proof is only ever about the definitions you gave it.

Those three theorems cover every possible pair of inputs. No test suite can say that. But look at what they are attached to: a Lean function.

In practice, the code we deploy is written in Go, Rust, or Java, not Lean. To prove something in Lean, you first rewrite your logic in Lean. The proof then covers that rewrite, not the Go code running in production. If the two ever differ, the proof still passes while the real code is wrong.

There are tools that verify existing code directly, such as Gobra for Go and Verus for Rust, but they sit on top of the language. Rattle's bet is to build verification into the language itself: write the code you would actually deploy, and prove things about *that* code.

---

## Division in Rattle

Without a contract, a Rattle version looks like plain Rust:

```rust
fn safe_divide(a: u32, b: u32) -> Option<u32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}
```

Even with no contract, Rattle is already proving something here. In Rattle, `a / b` is only allowed if the build can prove that `b` isn't zero. The `if b == 0` check is what makes that proof possible. When I deleted it and wrote just `a / b`, the build refused, with the counterexample `b = 0`.

So Rattle proves code is *safe* for free. But nothing in this code says what the returned value *means*.

With a contract, the function states it. Here is the full program I built and ran:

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

A few things that are new compared to Rust:

- `result` refers to the return value.
- `≡` is equality and `×` is "and". The text inside a clause is not Rattle code. It is a mathematical statement written in AnTT, and it never runs.
- `#[total]` promises that `divide` never panics and always returns.
- `#[unconfined]` lets `main` do IO like `println!`. A `main` like this can't have an `ensures`, so the contract lives on `divide`.
- `#![targets("x86_64-linux")]` tells the verifier the program only targets 64-bit Linux, so it doesn't have to prove everything for 32-bit machines too.

The `ensures` clause says what a quotient *is*: multiply it back by `b`, add the remainder, and you get `a` again. The second part, `a % b < b`, matters too. Without it, a smaller `result` with a bigger "remainder" could also satisfy the equation. With it, there is only one possible answer: the correct quotient.

Notice that the contract describes division without using `/`. A contract like `ensures { result ≡ a / b }` would be easy to prove, but it only checks division against itself. A proof is only as strong as the contract you write.

This is the same fact we proved in Lean as `division_reconstruction`. In Lean it was a separate theorem about the function. In Rattle it is part of the function's signature.

The contract creates two separate obligations:

1. **For the implementation:** whenever `0 < b`, the body must return a value that satisfies the `ensures` clause.
2. **For every caller:** before calling `divide`, the caller must prove that `b` is nonzero. Calling it with an unchecked divisor leaves an obligation the build cannot discharge.

The second one is the part I find most useful. The precondition is not a comment that says "please don't pass zero". It is a requirement the compiler enforces at every call site.

### But where are the inputs?

This was the part that took me longest to understand.

A unit test has inputs: `divide(12, 3)` should be `4`. In the contract above, there are no inputs anywhere. So does the compiler try lots of random numbers?

No. It treats `a` and `b` as **symbolic values**: `a` is *any* `u32`, and `b` is *any* `u32` greater than zero. The obligation is to show the property holds for all of them at once, by reasoning, not by running anything.

In the notation of Hoare logic, the classic way to write this, the contract reads as:

```text
{ b ≠ 0 }   result := a / b   { b * result + a % b = a  ∧  a % b < b }
```

"If the precondition holds before, the postcondition holds after."

It helps to put the different approaches side by side:

| Approach | What it does |
|---|---|
| Unit testing | Runs a few chosen inputs and checks the outputs |
| Fuzz testing | Runs many generated inputs, looking for a failure |
| Symbolic execution | Explores program paths using symbolic inputs |
| Theorem proving | Proves the property for every input allowed by the precondition |

A test tells you what happened for the inputs it ran. A proof tells you what happens for all of them.

### Building it

The crate also needs a `BUILD.bazel` file and a one-line proof file that tells Rattle to use its default tactic:

```antt
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

I didn't write a single line of proof myself. The default tactic proved the whole contract on its own. For a function this small, that is expected. For harder code, the tactic gets stuck and someone has to write the proof by hand, and that is exactly the kind of work an AI agent could take on. Then I ran it:

```text
$ bazel build //:divide
INFO: Build completed successfully

$ ./bazel-bin/divide
20 / 5 = 4
17 / 3 = 5
```

### Breaking it on purpose

A passing build is only convincing if a wrong program fails. So I broke it twice.

First, I changed the body from `a / b` to `a % b`, returning the remainder instead of the quotient. The build refused it and showed a counterexample:

```text
error: `divide` has goals that its tactic doesn't prove
    goal returns, line 8 : ⟦(b * result + a % b ≡ a) × (a % b < b)⟧
      -- The hypotheses hold, and the goal fails, ...
      -- `known.args.b` = `1`, `known.args.a` = `1`
```

With `a = 1` and `b = 1`, the remainder is `0`, and `1 * 0 + 0` is not `1`. Nobody wrote that test case. The verifier reasons about every input at once, and when the proof fails, it names one that breaks it.

Second, I put the body back and changed a call to `divide(17, 0)`:

```text
error: `main` has goals that its tactic doesn't prove
    goal println!divide-2-requires, line 14 : ⟦0 < b⟧ where b = 0
```

This time the error is in `main`, not in `divide`. The caller broke the precondition, so the caller is blamed. In Go, this mistake is only caught at runtime, as an error the caller has to remember to handle. The unproved version from the start of this post compiled the same call and crashed at runtime. With the contract, the program never gets built.

---

## When Does `ensures` Run?

Never. My first guess was that `ensures` is a runtime assertion, like an `assert!` checked every time the function returns. It isn't.

The clause is a mathematical statement, and it is proved during the build. No check is compiled into the binary. The Go version checks `b == 0` on every single call. Rattle's `divide` has no check inside it: at runtime it is just `a / b`. The check doesn't disappear, it moves to the caller. If `b` is only known at runtime, the caller must check it before calling `divide`, or the build fails. If `b` is a constant like `3`, no check is needed at all:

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

This builds and prints `17 / 3 = 5`, `average = 5` and `no items`. When I removed the `count == 0` check, the build failed on the call in `average`, with the goal `0 < b where b = args.count`.

So the contract itself costs nothing at runtime: the only checks left are the ones the caller truly needs. The cost moves to the build.

### What the build costs

Be prepared for the very first build in a new project to be slow. It is a one-time wait, but it is a long one.

I felt this directly. The first build of my two-function program took about **16 minutes** on a 12-core machine, and almost none of that was my code. A verified program can only rely on verified libraries, so Rattle first proves the ones underneath it: `core` and `std`, its standard library. `core` alone took about 7½ minutes.

Bazel caches those proofs, so that is a one-time cost per project. After that:

| Build | Time |
|---|---|
| First build, proving `core` and `std` too | ~16 minutes |
| Rebuild with no changes | ~2 seconds |
| Small edit, re-proving `divide` and `main` | ~10 seconds |
| Wrong body, rejected with a counterexample | ~5 seconds |

Ten seconds for two functions is still slow next to `go build`, and it grows with the code. More functions mean more obligations, and loops, invariants, or tricky arithmetic make each one harder to prove.

### Skipping proofs while you work

This is why `--unproved` exists. It skips the proofs entirely, so you can iterate as quickly as with any other compiler, then run the full build when you want the guarantee. Rattle also has a middle ground, `bazel run //:divide.dev`, which rechecks only what changed but gives no final verdict.

---

## What a Proof Does Not Give You

A passing proof means the code satisfies the contract you wrote. It does not mean the contract is the right one. If the specification is wrong, the proof will happily confirm the wrong thing.

It also depends on what you trust. Rattle's proofs are about the compiler's intermediate representation, and a verified backend carries them down to the machine code, which is the "all the way down" part of the promise. But the front end that turns source into that representation is trusted rather than proven correct, and so are the proof checker and the models of x86 and Linux. The front end is even known to silently miscompile some programs, and the proof then describes the miscompiled version, not the source as you read it. Rattle's [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md) spells these out.

Which raises an obvious question: do you still need tests?

---

## Can Proofs Replace Unit Tests?

Some of them, yes. A test checks the few inputs you picked. A proof covers every input. For `divide`, a test like `divide(17, 3) == 5` adds nothing once the contract is proved, because the build has already covered every input pair with `b > 0`. The same goes for tests that only check for crashes: Rattle proves there is no division by zero, no overflow and no out-of-bounds index before the program is ever built.

But tests still catch things a proof can't:

- **A wrong specification.** The proof only shows that the code matches the contract. A test like `average(20, 4)` printing `5` is an independent check that the contract says what you *meant*.
- **Code whose contract says little.** A function's output is only proved as far as its `ensures` goes. `main` and `average` have none, so the build only proves they have no overflow, division by zero or out-of-bounds index. Whether they print the right thing still needs tests.
- **The world outside the program.** Databases, networks, files and other services are outside what the proof covers, and so are the trusted parts listed above. Integration tests cover those.
- **Things nobody writes as contracts**, like performance, memory use and whether the UI looks right.

So proofs replace most tests of the form "does this function compute the right thing for every input". You keep a few example tests as a sanity check on the specification, plus the integration and end-to-end tests.

---

## Why This Is Interesting

The most exciting part of Rattle is not that it is another Rust-like language.

It is the workflow it makes possible. An AI agent writes the implementation and the contract, runs the build, reads the unresolved obligations, writes proofs, and repeats until everything passes. You do not have to trust the agent, because the agent does not decide whether the proof is valid. The checker does.

That changes the question from "did the tests pass?" to "is the specification right?". The second question is the one humans should be answering anyway.

Rattle is a research preview and is not meant for production. You can find it on [GitHub](https://github.com/anthropics/rattle). But it is a glimpse of what writing software could look like when proofs are as normal as tests.

---

## Words Worth Knowing

These were the terms I kept running into:

| Term | Meaning |
|---|---|
| Formal verification | Mathematically proving that a program meets its specification, for every input |
| Precondition (`requires`) | What must be true before a function runs |
| Postcondition (`ensures`) | What the function guarantees after it returns |
| Contract | The preconditions and postconditions together |
| Proof obligation | A statement the verifier must prove before the build succeeds |
| Symbolic value | A stand-in for *any* input, used instead of concrete test values |
| Counterexample | A concrete input that breaks a claim, shown when a proof fails |
| Tactic | An automated step that builds a proof, like `simp` in Lean or Rattle's default tactic |
| Proof checker | The part that verifies a proof is valid |
| Trusted computing base | Everything that must be correct for the guarantee to hold |
