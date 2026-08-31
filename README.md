# Buildkeeper

Buildkeeper is a product-agnostic control plane for supervised AI software development.

It is intended to help people describe bounded engineering work in plain language, let an AI worker prepare and verify a proposed change, and keep consequential decisions under human control.

## Status

This project is in early development. It is designed for different software products, repositories, and engineering workflows.

## Development

Buildkeeper requires Rust 1.85 or newer.

```sh
cargo run
cargo test
cargo clippy --all-targets --all-features -- -D warnings
```

## Initial principles

- The worker proposes changes; it does not approve its own work.
- Each product repository owns its architecture, policies, and verification.
- The control plane may narrow project authority but may not expand it.
- Work happens in an isolated workspace before it reaches a product branch.
- Approval is bound to the exact change that a human reviewed.
- Commit, merge, deployment, and release authority remain human-controlled.
- Policy changes cannot authorize themselves.
- New autonomy must be justified by evidence from controlled use.

## Current scope

The first phase is to define the mission, users, authority model, and product boundary. Implementation details remain open until those decisions are understood.
