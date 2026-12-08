# Contributing

- Open a pull request against `main`. Every change lands through a pull request.
- Run the checks before you push: `cargo fmt --all -- --check`,
  `cargo clippy --locked --all-targets --all-features -- -D warnings`,
  `cargo test --locked --all-features`, `cargo test --locked --no-default-features`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps --all-features` and
  `cargo deny check`.
- Add a test with each change. A fix starts with a test that fails before the fix.
- Add one line to `CHANGELOG.md` under `## Unreleased`. Start it with Added,
  Fixed, Improved, Changed or Removed and say what the user sees.
- Write comments, commit messages and error text in plain, short sentences.
- Do not commit secrets, personal data or machine-specific paths.

By contributing you agree that your work is licensed under Apache-2.0.
