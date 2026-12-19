# AnTT Playground

A small, self-contained AnTT project for practicing the proof assistant that powers Rattle's contracts and proofs.

## Commands

Run from the repository root (after building AnTT with `cd antt && cargo build --release -p antt`):

```sh
# Check the whole playground (exit 0 means every proof is complete and valid)
./antt/target/release/antt check study/antt-playground/src

# Interactive mode while editing (allows ?hole placeholders and prints their goals)
./antt/target/release/antt check --allow-holes study/antt-playground/src/Lib.antt

# Inspect the type of any definition
./antt/target/release/antt type study/antt-playground/src/Lib.antt larger_is

# Format the file and sort imports
./antt/target/release/antt fmt study/antt-playground/src/Lib.antt
```

## Suggested Exercises

Open [`src/Lib.antt`](src/Lib.antt) and try:
1. Replace `grind` in `larger_is` with `?goal` and run `antt check --allow-holes` to see what AnTT prints.
2. Break the definition of `larger` (e.g., swap `b` and `a`) and watch `larger_is` fail with a counterexample.
3. Uncomment the exercises at the bottom of `src/Lib.antt` and prove them using `omega`, `grind`, `simp`, or induction.
