# Abusing eBPF, Part 1 — execve counter

Companion code for Part 1 of the *Abusing eBPF* series.

## What this is

The simplest eBPF program that does something useful: a tracepoint on `sys_enter_execve` that increments a counter for every process exec on the box. Userspace prints the count once a second.

## Prereqs

- Linux 5.8+ (most things newer is fine).
- Rust nightly. The included `rust-toolchain.toml` pins it.
- `bpf-linker`: `cargo install bpf-linker`.
- `llvm-tools` rustup component (also in the toolchain file).

## Build & run

```bash
cargo build --release
sudo RUST_LOG=info ./target/release/execve-counter
```

Open another terminal and run anything — `ls`, `cat /etc/passwd`, `bash -c 'true'` — the count climbs.

## Layout

- `execve-counter-ebpf/` — the kernel-side program. `#![no_std]`, compiles to a BPF ELF.
- `execve-counter/` — the userspace loader. `build.rs` compiles the eBPF crate, the `include_bytes_aligned!` macro embeds the bytecode into the final binary.
