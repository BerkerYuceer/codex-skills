---
name: rust-fundamentals
description: Implement and review Rust ownership, borrowing, lifetimes, type design, and Cargo workspaces. Use for compiler ownership errors, crate boundaries, and Rust build or test setup.
---
# Rust fundamentals

- Inspect Cargo.toml, rust-toolchain.toml if present, and workspace configuration. Respect the project's edition, minimum Rust version, dependency features, and workspace package selection.
- Start ownership fixes by identifying who owns the value and how long each caller needs it. Prefer a borrowed slice or string when the caller retains ownership and the callee only reads. Move owned values when the callee must store them. Shorten borrow scopes or split fields before introducing cloning or shared ownership.
- Use explicit lifetimes to describe how valid input borrows relate to returned borrows. If data originates in the function and must outlive it, return an owned value. Keep recoverable failures in Result, preserve error sources when adding context, and use Option for ordinary absence.
- In a workspace, check the changed package and its enabled features first. Use cargo fmt --check, cargo check, cargo test, and cargo clippy as appropriate. Use --locked for reproducibility when the lockfile exists and should be preserved. Try --offline when dependencies are already cached. A missing offline dependency means validation is pending.
- Use rustup doc --book and rustup doc --std for installed references. Use cargo doc --no-deps --offline for repository APIs when dependencies are cached.
