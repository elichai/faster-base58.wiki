# Using faster-base58

`faster-base58` requires Rust 1.95 or newer. It has not yet been published to
crates.io, so use the repository dependency:

```toml
[dependencies]
faster-base58 = { git = "https://github.com/elichai/faster-base58" }
```

The root API provides owned and caller-buffer variants. Use
`max_encoded_len(n)` to size an encoding buffer. Decoding needs no more bytes
than its Base58 input length.

`no_alloc` never allocates internally, including on the first call and error
paths. It avoids the faster large-input conversions. The default API may use
workspace memory for those conversions. The optional `cache` feature enables
`std` and retains reusable tables.

Successful buffer calls leave the unused output tail untouched. On errors,
output contents and error precedence are unspecified. Conversion timing depends
on input values and length; it is not constant-time.

Read the [README](https://github.com/elichai/faster-base58/blob/main/README.md)
for examples and the full API contract.
