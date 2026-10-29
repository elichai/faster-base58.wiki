Welcome to the faster-base58 wiki!

`faster-base58` is a Rust implementation of Bitcoin Base58 encoding and
decoding. It is `no_std` by default and selects conversions by input size and
available CPU support.

## Start here

- [Using faster-base58](Using-faster-base58) — installation, API contracts, and
  feature choices.
- [Design](Design) — conversion families, automatic selection, and resource
  costs.
- [Performance](Performance) — measurement method, results, and caveats.
- [Correctness](Correctness) — tests, fuzzing, sanitizer runs, and proof scope.

## Canonical project material

The repository is the source of truth for versioned documentation:

- [README](https://github.com/elichai/faster-base58/blob/main/README.md)
- [Algorithms and resource costs](https://github.com/elichai/faster-base58/blob/main/DESIGN.md)
- [Performance and resource tradeoffs](https://github.com/elichai/faster-base58/blob/main/docs/performance.md)
- [Correctness and verification](https://github.com/elichai/faster-base58/blob/main/CORRECTNESS.md)
- [References and provenance](https://github.com/elichai/faster-base58/blob/main/REFERENCES.md)
