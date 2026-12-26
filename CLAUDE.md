# near-signer-connector-rs

The Rust side of NEAR Signer's camera transfer (QR codes): the `near-signer-qr` crate, used by
near-cli-rs, and a binary of the same name. The repository and the crate have different names; the
crate keeps the one it is published under. README.md describes both.

## Commands

- `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`.
- `scripts/test-interop.sh` checks the crate against near-connect-near-signer (JavaScript) and
  `near-signer-sim` from near-signer-ios (Swift); it needs both checkouts next to this one.

## Rules

- The wire format is specified in near-signer-ios's README ("Camera transfer"). The three
  implementations must stay byte for byte compatible; `cargo test` holds shared vectors.
- The binary keeps the commands and options of near-connect-near-signer's `near-signer-qr.mjs`.
- The public API is used by near-cli-rs: a breaking change needs a version that says so.
- `rust-version` in Cargo.toml is checked by CI.
- Commits follow Conventional Commits: release-plz writes CHANGELOG.md and picks the version from
  them. Don't edit either by hand.
