# Contributing

Thanks for helping. Bug reports, failing requests from a real OData client, and pull requests
are all welcome. Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Reporting a bug

Open an issue with the request (method, URL, body), the response you got, and the response you
expected. If a client library sent the request, name it and its version. A failing test is the
most useful report of all.

Report security problems privately instead: see [SECURITY.md](SECURITY.md).

## Building and testing

```bash
cargo test --workspace
```

The suite runs every scenario over HTTP through axum on SQLite, and again on PostgreSQL 17 in a
container through `testcontainers`. Without a Docker daemon the Postgres tests print a notice and
pass, so start Docker before you trust a green run. On CI they fail instead.

Before opening a pull request, run what CI runs:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
```

- **Snapshots.** Generated SQL and `$metadata` are pinned in
  `crates/odatabase/tests/snapshots`. Review changes with `cargo insta review` and commit them
  with the change that caused them.
- **Parsers.** `tests/parsers.rs` feeds mutated URLs and `$batch` bodies to the parsers on every
  run; `PARSER_ROUNDS=2000000` searches longer. `fuzz/` has coverage-guided targets for the same
  parsers, which CI runs for a minute each: `cargo +nightly fuzz run uri` with
  [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) runs one locally.
- **Macro errors.** `tests/ui` holds code the derive macros must reject, with the expected
  messages. After an intended change, regenerate them with
  `TRYBUILD=overwrite cargo test -p odatabase --test macros` and review the diff.
- **Clients.** `conformance/` runs third-party OData clients (.NET, Java, Python, UI5 and an
  OpenAPI converter) against a test server. CI runs them on every pull request. See
  [conformance/README.md](conformance/README.md) to run one locally.

## Making changes

- **Tests.** A new feature or fix comes with a test in `crates/odatabase/tests` that sends the
  request over HTTP. Run it on both databases.
- **Unsupported is better than wrong.** If a combination of features isn't handled, answer 501
  or 400 with a clear message, and list it under "Not implemented" in the README.
- **Safety.** Identifiers in SQL come from the model, and values are always bound parameters.
  Row protection, tenancy, query extensions and visibility must hold wherever a type is
  reached from: paths, `$expand`, `$filter`, lambdas, `$apply`, `$batch` and counts.
- **Public API.** Everything reachable from the `odatabase` crate needs documentation, which
  `missing_docs` enforces. The `odatabase-*` crates are internal: change them freely, but mark
  items that must be public only for other crates with `#[doc(hidden)]`.
- **Changelog.** Add a line to the Unreleased section of [CHANGELOG.md](CHANGELOG.md) for any
  change users will notice, and say how to migrate if it breaks something.

## Dependencies

CI builds with `Cargo.lock`, but users get the newest compatible versions.
[weekly.yml](.github/workflows/weekly.yml) tests those, checks them for advisories, and builds
the published crate in a new project. If it fails, update the lockfile and fix what broke, and
raise the version in `Cargo.toml` if older versions of the dependency aren't safe. Use only the
documented API of dependencies: `#[doc(hidden)]` items can go away in any release.

## License

By contributing, you agree that your contributions are licensed under the Apache License 2.0,
like the rest of the project.
