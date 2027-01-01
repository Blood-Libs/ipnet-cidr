# `ipnet_cidr` — Pure Blood Zero-Alloc IPv4/IPv6 CIDR Network Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ipnet-cidr/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ipnet-cidr/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ipnet-cidr@v0.1.0 --name ipnet_cidr`
> **Docs & Benchmarks:** [blood-libs.github.io/ipnet-cidr/](https://blood-libs.github.io/ipnet-cidr/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.599 ms | 1.068 ms | **Blood 1.78× faster** |
| WASM32 `Oz` gz | 16.2 KiB | 19.2 KiB | -16% |
| Native ELF / RSS | 210.0 KiB / 2104 KiB | 334.5 KiB / 2372 KiB | -37% ELF |
| LLVM Tests | 55/55 passed (1.02s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **IPv4/IPv6 CIDR network library** in pure **Blood `v0.0.26`**
with full semantic parity against [`krisprice/ipnet`](https://github.com/krisprice/ipnet)
(`2.12.3`, 907.2M+ downloads, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **Zero-Alloc IP Address Types (`ip.blood`, `@derive(Copy, Eq, Show)` + `Ord` + `Hash`):**
  - `Ipv4Addr` (`bits: u32`, 4 bytes) and `Ipv6Addr` (`hi: u64, lo: u64`, 16 bytes, 8-byte
    aligned), plus unified `IpAddr` (`V4`/`V6`).
  - Strict zero-allocation parsers (`parse`, `parse_bytes`, `parse_ipv4_bytes`,
    `parse_ipv6_bytes`, `parse_ip_bytes`) rejecting IPv4 leading zeros (`01.2.3.4`),
    over-compressed IPv6 (`ffff:...:ffff::ffff:ffff`), and invalid embedded IPv4 suffixes,
    while supporting mixed-case hex, `::` compression, and `::ffff:192.0.2.1`.
  - Canonical zero-allocation `format_into` and `to_str` (strict **RFC 5952** lowercase
    compression for IPv6).
  - Full saturating & bitwise arithmetic (`saturating_add`, `saturating_sub`,
    `saturating_sub_addr`, `bitand`, `bitor`, `bitxor`, `bitnot`, `leading_zeros`,
    `leading_ones`, `trailing_zeros`, `trailing_ones`, exact lexicographic `cmp`).
  - Contiguous netmask validation & conversion (`ipv4_mask_to_prefix`, `ipv6_mask_to_prefix`,
    `ip_mask_to_prefix`, `is_valid_netmask`).
- **CIDR Network Types (`net.blood`, `@derive(Copy, Eq, Show)` + `Ord` + `Hash`):**
  - `Ipv4Net`, `Ipv6Net`, `IpNet`: `new`, `new_assert`, `default`, `from_addr`,
    `with_netmask`, `parse`, `parse_bytes`, `parse_with_default_prefix`, `addr`,
    `prefix_len`, `max_prefix_len`, `netmask`, `hostmask`, `network`, `broadcast`, `trunc`,
    `contains_ip`, `contains_net`, `supernet`, `is_sibling`, `is_valid_netmask`,
    `format_into`, `push_into`, `to_str`.
  - **Zero-Alloc `std.Iter` Cursors:**
    - `Ipv4Subnets` / `Ipv6Subnets` / `IpSubnets` (`net.subnets(new_prefix_len)` and
      minimal CIDR range decomposition `Ipv4Subnets.new(start, end, min_prefix_len)`).
    - `Ipv4AddrRange` / `Ipv6AddrRange` / `IpAddrRange` (`net.hosts()` matching RFC 3021 /
      `ipnet 2.12.3` for `/30`, `/31`, `/32`, `/126`, `/127`, `/128`, with fused forward,
      double-ended `next_back`, `nth`, `nth_back`, `min`, `max`, `last`, `count_u64` /
      `count_u128`).
- **Route Aggregation / Supernetting (`aggregate.blood`):**
  - `aggregate_v4` / `Ipv4Net.aggregate` (packs `(network, broadcast)` into `u64` keys,
    sorts via Blood's hybrid MSD/LSD radix sort `std.Vec.sort_u64`, merges and emits minimal
    supernets in a single streaming pass).
  - `aggregate_v6` / `Ipv6Net.aggregate` and `aggregate` / `IpNet.aggregate` with 100%
    parity against `ipnet 2.12.3` (including Issues `#44` and `#71` at `0.0.0.0/1 + 128.0.0.0/1`,
    `u32::MAX - 1`, and `u128::MAX - 1`).
- **RFC 6890 / RFC 6598 Predicates:**
  - `is_private`, `is_loopback`, `is_link_local`, `is_multicast`, `is_documentation`,
    `is_cgnat` on both IP address and CIDR network types (plus `is_unspecified`,
    `is_broadcast`, `is_benchmarking`, `is_global`, `is_ipv4_mapped`, `to_ipv4_mapped`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `Ipv4Net.parse_bytes`,
  `Ipv6Net.parse_bytes`, `IpNet.parse_bytes`, `with_netmask`, `ipv4_mask_to_prefix`,
  `ipv6_mask_to_prefix`, `network`/`broadcast`/`netmask`/`hostmask`/`supernet`,
  `contains_ip`/`contains_net`, `Ipv4Subnets`, `Ipv6Subnets`, `IpSubnets`, `Ipv4AddrRange`,
  `Ipv6AddrRange`, `IpAddrRange`, IP arithmetic, and `format_into` all pass
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Verified & fuzz-hardened:** 55 tests across `ip_tests.blood`, `net_tests.blood`, and
  `aggregate_and_property_tests.blood`, including all upstream `ipnet 2.12.3` regression
  tests (Issues `#11`, `#32`, `#44`, `#70`, `#71`, `#77`, `#78`), 6 `@budget(max_heap_allocs: 0)`
  proofs, 5 `std.Tape` property tests (round-trip, aggregation idempotence/minimality/exact
  coverage, subnet partition), and arbitrary-byte zero-trap fuzzing.

## Installation

Add `ipnet_cidr` to your `package.blood`:

```blood
Package {
    name: "my_router"
    src: "."
    deps: [
        Dep { name: "ipnet_cidr", git: "https://github.com/Blood-Libs/ipnet-cidr", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Inspect, Check Containment & Split Subnets

```blood
let net: ipnet_cidr.Ipv4Net = ipnet_cidr.Ipv4Net.parse("10.1.2.3/24")?
assert net.network().to_str() == "10.1.2.0"
assert net.broadcast().to_str() == "10.1.2.255"
assert net.netmask().to_str() == "255.255.255.0"
assert net.trunc().to_str() == "10.1.2.0/24"
assert net.contains_ip(ipnet_cidr.Ipv4Addr.parse("10.1.2.200")?)
assert net.is_private()

// Zero-alloc subnet splitting
let count: u64 = 0u64
for sub in net.subnets(26u8)? {
    let _ = sub.network()
    count += 1u64
}
assert count == 4u64
```

### Route Aggregation (Supernetting)

```blood
let routes: Vec<ipnet_cidr.IpNet> = [
    ipnet_cidr.IpNet.parse("10.0.0.0/24")?,
    ipnet_cidr.IpNet.parse("10.0.1.0/24")?,
    ipnet_cidr.IpNet.parse("10.0.2.0/24")?,
    ipnet_cidr.IpNet.parse("fd00::/18")?,
    ipnet_cidr.IpNet.parse("fd00:4000::/18")?,
]
let agg: Vec<ipnet_cidr.IpNet> = ipnet_cidr.aggregate(routes.view_of())
// -> ["10.0.0.0/23", "10.0.2.0/24", "fd00::/17"]
assert agg.len() == 3u64
```

## Parity & Coverage vs Upstream `ipnet 2.12.3`

| Capability | Upstream `ipnet 2.12.3` | `ipnet_cidr` `v0.1.0` |
|---|---|---|
| `Ipv4Addr` / `Ipv6Addr` / `IpAddr` + `Ord` / `Hash` / `Eq` | `std::net` / `core::net` | Yes (`4B` `u32` + `16B` `(hi, lo)`, zero-alloc) |
| `IpAdd`, `IpSub`, `IpBitAnd`, `IpBitOr` (+ `bitxor`/`bitnot`) | Yes | Yes (`saturating_add`, `saturating_sub`, `saturating_sub_addr`, `bit*`) |
| `Ipv4Net`, `Ipv6Net`, `IpNet` constructors (`new`, `new_assert`, `default`, `with_netmask`) | Yes | Yes |
| `ipv4_mask_to_prefix`, `ipv6_mask_to_prefix`, `ip_mask_to_prefix` | Yes | Yes (`+ is_valid_netmask`) |
| Strict CIDR parsing (`FromStr`) + host-default parsing | `FromStr` (strict CIDR) | Yes (`parse`, `parse_bytes`, `parse_with_default_prefix`) |
| `addr`, `prefix_len`, `max_prefix_len`, `netmask`, `hostmask`, `network`, `broadcast`, `trunc` | Yes | Yes |
| `supernet`, `is_sibling`, `contains_ip`, `contains_net` | Yes (`Contains<T>`) | Yes |
| `hosts()` (`Ipv4AddrRange`, `Ipv6AddrRange`, `IpAddrRange`, RFC 3021 `/31`, double-ended, `nth`, `nth_back`) | Yes | Yes (`std.Iter`, `@budget(max_heap_allocs: 0)`) |
| `subnets()` (`Ipv4Subnets`, `Ipv6Subnets`, `IpSubnets`, Issue `#70` safe) | Yes | Yes (`std.Iter`, `@budget(max_heap_allocs: 0)`) |
| `aggregate` (`aggregate_v4`, `aggregate_v6`, `aggregate`, Issues `#44` & `#71`) | Yes (`alloc` feature) | Yes (radix-accelerated IPv4 + single-pass merge/emit) |
| RFC 5952 canonical formatting (`format_into`, `to_str`) | `Display` | Yes (`@budget(max_heap_allocs: 0)` `format_into` + `to_str`) |
| RFC 6890 / RFC 6598 predicates (`is_private`, `is_cgnat`, etc.) | Partial (on `std::net` nightly) | Yes (on both addresses and CIDR networks) |
| Optional `serde` / `schemars` JSON Schema bindings | Optional features | Out of scope (pure core, zero external deps) |

## Known Limitations

- Optional third-party serialization crates from Rust (`serde`, `heapless`, `schemars08`,
  `schemars1`) are intentionally omitted to keep `ipnet_cidr` dependency-free (`std` only);
  callers needing JSON or binary encoding can format via `format_into`/`to_str` or serialize
  the `Copy` fields `(bits, prefix_len)` / `(hi, lo, prefix_len)` directly.
- Because Blood `v0.0.26` does not have a primitive `u128`, `Ipv6Addr` exposes `(hi: u64, lo: u64)`
  and `Ipv6AddrRange.count_u128()` returns `Option<(u64, u64)>` (`.None` only for the full
  `2^128` range `::/0`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ipnet` 2.12.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`5232162450421267617`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 265-ipnet-cidr Benchmark Workload (BGP/Cloud IPv4 & IPv6 CIDR Aggregation + Lookup)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.599 ms/call | 1.068 ms/call | **Blood 1.78× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2104 KiB | 2372 KiB | -11% |
| **Native ELF binary** (stripped release) | 210.0 KiB | 334.5 KiB | -37% |
| **Release build time** (cold) | 3.2s | 2.4s | 0.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.814 ms/call | 1.630 ms/call | **Blood 2.00× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 60.3 KiB / **21.2 KiB** | 68.0 KiB / 24.6 KiB | -14% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 37.1 KiB / **16.2 KiB** | 49.1 KiB / 19.2 KiB | -16% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=55 executed=55 passed=55 failed=0 skipped=0 refused=0` (1.02s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.78× faster natively** (`0.599 ms` vs `1.068 ms`) and **Blood is 2.00× faster in WASM32** (-16% `Oz` gz), with `0 unsafe`, `caps: []`, -37% native ELF, and -11% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
