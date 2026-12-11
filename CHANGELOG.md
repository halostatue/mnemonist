# Mnemonist Changelog

## 1.0.2 / 2026-12-11

- Updated dependencies and minimum version of Elixir to 1.17.

- Fixed compile warnings with Elixir 1.20.

## 1.0.1 / 2026-01-25

- Fixed tests. We were using a single language in Trezor seed tests instead of
  testing all languages. This expanded the number of tests from ~300 to ~2500.

- Added [usage rules](usage-rules.md) for use with [`usage_rules`][urules].

  The usage rules were built with the assistance of [Kiro][kiro].

## 1.0.0 / 2025-08-25

- Initial release.

[kiro]: https://kiro.dev
[urules]: https://github.com/ash-project/usage_rules
