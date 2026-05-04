# Rust Lab — Guess the Number

A small CLI game written in Rust: the program picks a random integer from **1** to **100**, and you try to guess it. After each guess you get feedback (**too small**, **too big**, or **you win**).

## Requirements

- [Rust](https://www.rust-lang.org/tools/install) (stable toolchain)

## Run

```bash
cargo run
```

Enter a number when prompted. Invalid input is ignored and you are asked again.

## Project layout

| Path | Role |
|------|------|
| `src/main.rs` | Entry point and game loop |
| `Cargo.toml` | Package metadata and dependencies |

## Dependencies

- **[rand](https://crates.io/crates/rand)** — random number generation (`rand` 0.10 API: `rand::rng()`, `random_range`).

## Crate note

The package name in `Cargo.toml` is `hello_cargo`; the repository folder is **Rust-Lab**.
