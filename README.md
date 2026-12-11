# Mnemonist

[![Hex Version](https://img.shields.io/hexpm/v/mnemonist?style=for-the-badge "Hex Version")](https://hex.pm/packages/mdex_custom_heading_id)
[![Hex Docs](https://img.shields.io/badge/hex-docs-lightgreen.svg?style=for-the-badge "Hex Docs")](https://hexdocs.pm/mnemonist)
[![Apache 2.0](https://img.shields.io/hexpm/l/mnemonist?style=for-the-badge&label=licence "Apache 2.0")](https://github.com/halostatue/mdex_custom_heading_id/blob/main/LICENCE.md)
[![MIT](https://img.shields.io/hexpm/l/mnemonist?style=for-the-badge&label=licence "MIT")](https://github.com/halostatue/mdex_custom_heading_id/blob/main/LICENCE.md)
![Coverage](https://img.shields.io/coverallsCoverage/github/halostatue/mnemonist?style=for-the-badge "Coverage")

- code :: <https://github.com/halostatue/mnemonist>
- issues :: <https://github.com/halostatue/mnemonist/issues>

> [**_mnemonist_**][wiktionary] `ˈniːmənɪst` (noun, plural **_mnemonists_**)
>
> Someone able to perform feats of memory, especially by using mnemonic
> techniques.

Mnemonist is a complete modern implementation of [BIP-39][bip39] for Elixir.
It supports all BIP-39 supported language word lists and is validated against
the [Trezor test vectors][trezor-test-vectors].

Mnemonist is largely based on [LanfordCai/mnemonic][lc-mnemonic]'s
implementation, including the use of `m::crypto` for PBKDF2 implementation,
but has been influenced by the following projects:

- [aerosol/mnemo](https://github.com/aerosol/mnemo)
- [ayrat555/mnemoniac](https://github.com/ayrat555/mnemoniac)
- [izelnakri/mnemonic](https://github.com/izelnakri/mnemonic)
- [rudebono/bip39](https://github.com/rudebono/bip39)
- [trezor/python-mnemonic](https://github.com/trezor/python-mnemonic)

## Installation

Mnemonist can be installed by adding `mnemonist` to your list of dependencies
in `mix.exs`:

```elixir
def deps do
  [
    {:mnemonist, "~> 1.0"}
  ]
end
```

Documentation, including usage, is found on [HexDocs][docs].

## Semantic Versioning

`Mnemonist` follows [Semantic Versioning 2.0][semver].

[bip39-wordlists]: https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md
[bip39]: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
[docs]: https://hexdocs.pm/mnemonist
[hexpm]: https://hex.pm/packages/mnemonist
[lc-mnemonic]: https://github.com/LanfordCai/mnemonic
[licence]: https://github.com/halostatue/mnemonist/blob/main/LICENCE.md
[mdex]: https://hex.pm/packages/mdex
[semver]: https://semver.org/
[trezor-test-vectors]: https://github.com/trezor/python-mnemonic/blob/master/vectors.json
[wiktionary]: https://en.wiktionary.org/wiki/mnemonist
