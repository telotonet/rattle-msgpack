# rattle-msgpack

[![verify](https://github.com/telotonet/rattle-msgpack/actions/workflows/verify.yml/badge.svg)](https://github.com/telotonet/rattle-msgpack/actions/workflows/verify.yml)

A small [MessagePack](https://github.com/msgpack/msgpack/blob/master/spec.md) encoder and decoder for
Rattle, with machine-checked guarantees: the decoder never panics
and always terminates, whatever bytes it is given, and decoding what the encoder writes gives the value
back.

This is an unofficial library. It is not affiliated with or endorsed by Anthropic. Rattle is a research
preview, and this library was checked against upstream commit `3237c14`.

## What it covers

The library works one token at a time:

```rattle
pub enum Token {
    Nil,
    Bool(bool),
    UInt(u64),
    Int(i64),
    Str(Vec<u8>),
    Bin(Vec<u8>),
    Array(u32),   // the header of an array of this many elements
    Map(u32),     // the header of a map of this many key-value pairs
}

pub fn encode(token: &Token, out: &mut Vec<u8>) -> bool
pub fn decode(input: &[u8]) -> Option<(Token, usize)>
```

- `encode` appends a token to `out` in its shortest form and returns `true`. A `Str` or `Bin` of 2^32
  bytes or more has no encoding: `out` is then left as it was and the result is `false`.
- `decode` reads the token at the front of `input` and returns it with the number of bytes that it
  takes. Call it again on the rest of the input for the next token. It returns `None` if the input is
  empty or cut short, or starts with a float (`0xca`, `0xcb`), an extension (`0xc7`-`0xc9`,
  `0xd4`-`0xd8`) or the unused marker `0xc1`.
- Arrays and maps are written as a header token followed by their elements (and, for a map, keys and
  values in turn), which is how MessagePack lays them out. Nesting is up to the caller.
- Every integer format is read: positive and negative fixint, `uint8`-`uint64` and `int8`-`int64`.
  A non-negative value comes back as `UInt` and a negative one as `Int`, whatever format it was in.
  `encode` writes a non-negative `Int(n)` exactly as `UInt(n)`.
- `Str` holds raw bytes. Neither direction checks that they are UTF-8.

## What is proved

Every function in `src/lib.rt` is `#[total]`: it never panics, has no undefined behaviour, and returns
on every input. For `decode` this means that no byte string, however malformed or truncated, can make
it panic, index out of bounds, overflow or loop.

The format itself is written down once, as plain functions on lists of bytes, in
[`specs/Lib.antt`](specs/Lib.antt): `encode` gives the bytes of a token (for example
`uint n = cond (ltb n 128) [ n ] (cond (ltb n 256) [ 204, n ] ...)`), and `decode` reads a token by its
marker byte, in a table that follows the MessagePack specification line by line.

The code is proved to compute exactly these functions:

```rattle
pub fn encode(token: &Token, out: &mut Vec<u8>) -> bool
    ensures { specs.Wrote (specs.encode token.now) result out.old out.new }
```

where `Wrote (Some bytes)` means that the result is `true` and `out.new ≡ out.old ++ bytes`, and
`Wrote None` means that the result is `false` and `out` is unchanged.

```rattle
pub fn decode(input: &[u8]) -> Option<(Token, usize)>
    ensures value { result ≡ specs.decode input.now }
    ensures round_trip {
        (t : types.Token) (bytes rest : List ℕ)
        → specs.encode t ≡ Some bytes → input.now ≡ bytes ++ rest → result ≡ Some (specs.normal t, length bytes)
    }
```

`round_trip` says that if `input` starts with the encoding of any token `t`, followed by anything at
all, then `decode` returns `t` and the exact length of its encoding. `normal t` is `t` itself, except
that a non-negative `Int(n)` is `UInt(n)`. It rests on the theorem `decode-encode` in
[`proofs/RoundTrip.antt`](proofs/RoundTrip.antt):

```antt
pub decode-encode : (t : Token) (bytes rest : List ℕ) → encode t ≡ Some bytes
    → decode (bytes ++ rest) ≡ Some (normal t, length bytes)
```

Together with the contract of `encode`, this means that the bytes that `encode` appends are read back
by `decode` as the same token, also in the middle of a longer stream.

The `#[test]` functions in `src/lib.rt` check concrete vectors from the MessagePack specification
(`300` is `cd 01 2c`, `-1` is `ff`, `-129` is `d1 ff 7f`, `"hi"` is `a2 68 69`, and inputs that are
cut short or unsupported). They are `#[total]`, so each of their assertions is proved to hold, and
they cannot fail when run.

The build uses no axioms, no unproved modules and no foreign code.

## What is not proved

- That `specs/Lib.antt` matches the MessagePack specification. It is short and meant to be read
  against it, and the tests pin down known vectors, but no machine check relates the two.
- `encode (decode bytes) = bytes`. The decoder accepts every integer, string and length format, also
  ones that are longer than needed, while the encoder always picks the shortest, so this does not hold
  and is not claimed.
- Anything about floats, extension types or timestamps, which are not supported.
- That a `Str` is valid UTF-8.
- As with every Rattle contract, running out of stack or memory is not ruled out: `decode` allocates a
  `Vec` for a string or byte array, and `encode` grows `out`.

## Using it

Rattle has no package manager yet, so depend on this repository as a Bazel module. You need a checkout of [anthropics/rattle](https://github.com/anthropics/rattle) at commit `3237c14`.

```starlark
# MODULE.bazel
bazel_dep(name = "rattle")
local_path_override(module_name = "rattle", path = "/path/to/rattle/rattle")

bazel_dep(name = "rattle_msgpack")
git_override(module_name = "rattle_msgpack", remote = "https://github.com/telotonet/rattle-msgpack.git", branch = "main")
```

```starlark
# BUILD.bazel
load("@rattle//bazel:rules.bzl", "rattle_library")

rattle_library(name = "mine", deps = ["@rattle//library/std", "@rattle_msgpack//:msgpack"])
```

To check every proof in this repository on its own:

```sh
bazel build --override_module=rattle=/path/to/rattle/rattle //:msgpack
```

CI does the same on each push, using a community-built toolchain image (see `.github/workflows/verify.yml`).

## License

Apache-2.0, see [LICENSE](LICENSE).
