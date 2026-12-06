# About this fork

This repository is a fork of [ramosbugs/oauth2-rs](https://github.com/ramosbugs/oauth2-rs),
maintained by Brian Macy. The changes live on the `jiff` branch; `main` is kept identical to
upstream `main` so that upstream changes merge cleanly.

The fork exists so that downstream projects can depend on `oauth2` with a strict `cargo deny`
policy (`unmaintained = "all"`, `unsound = "all"`, `yanked = "deny"`, no ignored advisories).
Upstream `oauth2` 5.x depends on `chrono`, which is flagged as unmaintained by
[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543).

It is not published to crates.io. Depend on it by git revision:

```toml
oauth2 = { git = "https://github.com/brianmacy/oauth2-rs", rev = "<commit>" }
```

## Base

Upstream `main` at commit `72ce74401c26eb4dc85dcbfde587bbcfc149e3ae`
("Bump oauth2-reqwest to 0.1.0-alpha.3"). The crate version is left at upstream's `5.1.0`;
only the `repository` metadata points at this fork.

## Changes

| Change | Reason | Upstream reference |
| --- | --- | --- |
| Replace `chrono` with `jiff` 1.x (commits cherry-picked from upstream PR #355 by Alexander van Saase, with `-x` provenance) | `chrono` is unmaintained (RUSTSEC-2026-0543) | [issue #351](https://github.com/ramosbugs/oauth2-rs/issues/351), [PR #355](https://github.com/ramosbugs/oauth2-rs/pull/355) |
| Bump MSRV from 1.71 to 1.85; replace `Cargo-1.71.lock` with `Cargo-1.85.lock`; CI MSRV job uses 1.85.0; elide two lifetimes that clippy 1.85 flags in upstream code | `jiff` 1.x requires Rust 1.85; PR #355 did not update the MSRV | PR #355 follow-up |
| Enable `jiff`'s `js` feature on `wasm32` targets | `chrono` was built with `wasmbind`, so the default device-flow clock worked on `wasm32-unknown-unknown`; without `js`, `Timestamp::now()` panics there | PR #355 follow-up |
| Serialize `exp`/`iat`/`nbf` with floor semantics (keep `jiff`'s deserializer) | `jiff`'s `second::optional` serializer truncates pre-epoch fractional timestamps toward zero; the previous implementation rounded down | PR #355 follow-up |
| Tests for timestamp (de)serialization and device-flow timeout arithmetic | Cover the reimplemented behavior: integer-second round trips, negative values, rejection of float/string forms, range limits, overflow | PR #355 follow-up |
| CI: remove the `cargo audit --ignore RUSTSEC-2020-0159` chrono exemption | `chrono` is no longer a dependency | |
| `deny.toml` with a strict policy | Enforce the goal of the fork (`cargo deny check`, `cargo deny --all-features check`) | |

## Public API changes (breaking)

| Item | Upstream | This fork |
| --- | --- | --- |
| `TokenIntrospectionResponse::exp`, `iat`, `nbf` | `Option<chrono::DateTime<Utc>>` | `Option<jiff::Timestamp>` |
| `StandardTokenIntrospectionResponse::set_exp`, `set_iat`, `set_nbf` | `Option<chrono::DateTime<Utc>>` | `Option<jiff::Timestamp>` |
| `DeviceAccessTokenRequest::set_time_fn` | `Fn() -> chrono::DateTime<Utc>` | `Fn() -> jiff::Timestamp` |

The wire format is unchanged: `exp`, `iat` and `nbf` are (de)serialized as integer seconds since
the Unix epoch, and floats and strings are rejected, as before.

Observable differences from `chrono`:

- `jiff::Timestamp` covers roughly years -9999 to 9999 (`Timestamp::MIN`/`Timestamp::MAX`), while
  `chrono::DateTime<Utc>` covers roughly +/-262,000 years. Introspection timestamps outside the
  `jiff` range now fail to deserialize, and a device-flow timeout that would end past
  `Timestamp::MAX` fails with "failed to calculate timeout". `Timestamp::MAX` is
  9999-12-30T22:00:00Z (about 26 hours before 9999-12-31T23:59:59Z), so the "never expires"
  sentinel `253402300799` that some servers emit is also rejected.
- A device-flow timeout longer than `i64::MAX` seconds fails conversion (chrono's limit was
  `i64::MAX` milliseconds); both are far outside the representable range anyway.
- Neither library represents leap seconds in Unix timestamps; there is no change there.

## Merging upstream

```sh
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout jiff && git merge -S main
```

Then re-run `cargo test --all-features`, `cargo clippy --all-targets --all-features`,
`cargo deny check` and `cargo deny --all-features check`. If upstream merges PR #355 or an
equivalent, prefer upstream's version of the conflicting files.

## Retirement

The upstream maintainer has said replacing `chrono` is a breaking change for the next major
release of `oauth2` (and `openidconnect`). Once upstream releases an equivalent, downstream
projects should move back to the crates.io release and this fork should be archived.
