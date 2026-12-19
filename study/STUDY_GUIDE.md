# Rattle & AnTT Study Guide

A practical, human-friendly guide to understanding and experimenting with **Rattle** (a Rust-like formally verified systems language) and **AnTT** (its cubical type theory proof assistant).

---

## 1. What Is Rattle?

Normally, you gain confidence in software by writing **tests**, which only check the specific inputs you thought of.

**Rattle** takes a different approach—**formal verification**:
- You write systems code in a Rust-like syntax (`.rt` files).
- You attach mathematical **contracts** (`requires` / `ensures`) to functions and **invariants** (`ghost` fields) to types.
- The compiler converts your code and contracts into proof obligations and refuses to build unless **AnTT** machine-checks a mathematical proof that the code satisfies its contract for *every possible input*.
- Its verified optimizing backend carries those guarantees all the way down to the final **x86-64 Linux** executable bytes (modeled in `x86-model/`).

### The Three Pillars of This Repository

| Folder | Role |
|---|---|
| [`rattle/`](../rattle/README.md) | The Rattle language, compiler, program logic, standard library, and verified examples |
| [`antt/`](../antt/README.md) | **AnTT**, the dependent type theory and proof assistant used for specs and proofs |
| [`x86-model/`](../x86-model/README.md) | Executable formal model of x86-64 CPUs and Linux processes (in Lean and AnTT) |

### Why It Matters for LLM-Generated Code
When LLMs write complex, low-level, high-performance code (including `unsafe` or SIMD/inline assembly), reviewing every line of code is hard and error-prone. With Rattle, an LLM can write both the fast implementation *and* the proof, and a human reviewer only has to audit the **short contract/spec**—because AnTT mathematically verifies the proof.

> **Note:** Rattle is an unmaintained **research preview** and is **not security audited**. Do not use it in production or to verify untrusted/malicious code (see [`rattle/docs/THREAT_MODEL.md`](../rattle/docs/THREAT_MODEL.md)).

---

## 2. Simple → Complex Examples

### Level 1: Rust Dialect (Memory Safety Only, Zero Proofs)
Start from ordinary Rust with `#![dialect(Rust)]`. Rattle proves memory safety automatically—no contracts or handwritten proofs required—though the program may still panic, loop forever, or return the wrong answer.

See [`rattle/tests/programs/hello/src/main.rt`](../rattle/tests/programs/hello/src/main.rt):
```rattle
#![dialect(Rust)]

use std::io::{self, Write};
use std::process::ExitCode;

fn main() -> io::Result<ExitCode> {
    let text = "hello\n";
    io::stdout().write_all(text.as_bytes())?;
    Ok(ExitCode::SUCCESS)
}
```

### Level 2: Simple Mathematical Contract (`#[total]` + `ensures`)
In plain Rattle, `#[total]` guarantees the function never panics and always terminates, and `ensures` states what the return value must equal in AnTT:

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

Its mathematical spec in `specs/Lib.antt`:
```antt
abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x
```

See the full crate in [`rattle/tests/programs/separate/a/`](../rattle/tests/programs/separate/a).

### Level 3: Type Invariants & Models (`ghost` Fields)
Types can enforce mathematical invariants at zero runtime cost using `ghost` fields (which exist only during proof checking):

```rattle
use std::marker::Model;

#[derive(Drop)]
pub struct Even {
    n: u8,
    ghost even: { n % 2 ≡ 0 },
}

impl Model for Even {
    ghost Value = { ℕ };
    ghost Even = { λ n. n };
}
```
Any code constructing or modifying an `Even` must prove `n % 2 ≡ 0`, and any caller holding an `Even` can rely on it without runtime checks.

### Level 4: Loops, Invariants, and Termination Measures
In plain Rattle, `+`, `-`, `*`, `/`, `[i]`, and `as` have **no runtime overflow or bounds checks**—they generate proof obligations instead. For loops, you provide a **loop invariant** (what stays true on every iteration) and a **measure** (a natural number that strictly decreases each iteration, proving termination) in `proofs/Invariants.antt`:

```rattle
#[total]
pub fn find(items: &[u32], key: u32) -> Option<usize>
    ensures hit  { (i : ℕ) → result ≡ Some i → item_at items.now i ≡ Some key }
    ensures miss { result ≡ None → (i : ℕ) → item_at items.now i ≢ Some key }
{
    let mut i = 0;
    while i < items.len() {
        if items[i] == key { return Some(i); }
        i += 1;
    }
    None
}
```

### Level 5: Verified `unsafe` Code & Syscall (IO) Contracts
Unlike Rust, Rattle verifies `unsafe` blocks too. In [`rattle/tests/programs/vec/vec/src/lib.rt`](../rattle/tests/programs/vec/vec/src/lib.rt), `Vec::at` performs raw pointer arithmetic with no runtime bounds check because every caller must prove `index < length self.now`:

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

For IO, [`rattle/tests/programs/cat/src/main.rt`](../rattle/tests/programs/cat/src/main.rt) proves properties directly over the stream of Linux `read`/`write` system calls using `always io { ... }` and `ensures io { ... }`.

### Level 6: Full End-to-End Systems Verification
- **Verified Compiler ([`rattle/examples/exprc/README.md`](../rattle/examples/exprc/README.md)):** Compiles an expression language to x86-64 Linux ELF binaries, with a one-line theorem proving the emitted binary prints the exact output of the reference interpreter.
- **Verified `zlib` ([`rattle/examples/zlib/README.md`](../rattle/examples/zlib/README.md)):** Three implementations—including one with **hand-written inline AVX-512 assembly**—all verified against a 500-line reference decoder, outperforming `libdeflate` in preliminary decompression benchmarks.
- **Verified Ray Tracer ([`rattle/examples/ray_tracer/README.md`](../rattle/examples/ray_tracer/README.md)):** Verified from real-number rendering physics down to floating point, SIMD, and multithreading.

---

## 3. Does Rattle Replace Sandboxes (like NoNo) or LLM Evals?

**No.** They operate at completely different layers and complement each other:

| Layer | What It Guarantees | What It Does **Not** Cover |
|---|---|---|
| **Rattle (Formal Verification)** | A compiled binary obeys a specific formal mathematical spec (no UB, no panics, exact behavior). | Cannot verify whether the spec matches human intent; does not protect against hostile build files, resource exhaustion (OOM/stack overflow), or unverified binaries. |
| **Secure Sandboxes (NoNo, containers, microVMs, seccomp)** | **Runtime containment**—limits filesystem, network, secrets, and syscalls for untrusted or misbehaving agents/code. | Cannot prove that the code running inside the sandbox is bug-free or computes the right answer. |
| **LLM Evals** | Measures **probabilistic model behavior** on open-ended tasks (reasoning, instruction following, safety, prompt-injection resistance, writing the right spec). | Cannot mathematically rule out edge-case bugs in generated code. |

**Takeaway:** Keep **sandboxes** for runtime blast-radius containment, keep **evals** to measure model quality/safety, and think of **Rattle** as a mathematical correctness verifier for high-assurance code components with crisp specifications.

---

## 4. Hands-On Study Plan

### Platform Note
- **AnTT (`antt/`)** is a Rust binary and builds/runs natively on **macOS (Apple Silicon & Intel)** and Linux.
- **Rattle (`rattle/`)** currently targets **x86-64 Linux with AVX2** only (bootstrapping the compiler from source requires ~32 GiB RAM and 4–6 hours on 12 cores; see [`rattle/README.md`](../rattle/README.md#building-from-source)).

### Stage 1: Mental Model (30–60 mins)
1. Read [`rattle/docs/GUIDE.md`](../rattle/docs/GUIDE.md).
2. Read [`rattle/docs/THREAT_MODEL.md`](../rattle/docs/THREAT_MODEL.md).

### Stage 2: Hands-On AnTT Practice (2–4 hours, works natively on macOS)
1. Build AnTT:
   ```sh
   cd antt && cargo build --release -p antt
   ```
2. Try the local playground in [`study/antt-playground/`](antt-playground/):
   ```sh
   ./antt/target/release/antt check study/antt-playground/src
   ```
3. Read [`skills/antt/SKILL.md`](../skills/antt/SKILL.md) and [`antt/docs/primer.md`](../antt/docs/primer.md).
4. Practice the interactive proof loop:
   - Replace a proof body with `?goal` and run `antt check --allow-holes study/antt-playground/src/Lib.antt`
   - Use `omega` (linear arithmetic), `grind` (arithmetic + cases + equalities), `rw` / `simp` (rewriting), and structural recursion (induction).

### Stage 3: Read Real Rattle Crates (1–2 hours)
Inspect `src/`, `specs/`, and `proofs/` side by side:
1. [`rattle/tests/programs/separate/a/`](../rattle/tests/programs/separate/a) — minimal function + spec + proof.
2. [`rattle/tests/programs/vec/vec/`](../rattle/tests/programs/vec/vec) — verified `unsafe` data structure.
3. [`rattle/tests/programs/cat/`](../rattle/tests/programs/cat) — verified IO.
4. [`rattle/examples/exprc/`](../rattle/examples/exprc) — verified compiler.

### Stage 4: Compile & Verify Full Rattle Programs (x86-64 Linux)
On an x86-64 Linux host with AVX2, `rustup`, and `bazelisk`:
```sh
cd rattle
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh
echo hello | bazel run //tests/programs/cat
```
Use `bazel run //PACKAGE:NAME.dev` for fast incremental proof checking while iterating, and `bazel build //PACKAGE:NAME` for the final verified verdict.
