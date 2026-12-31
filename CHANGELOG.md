# Changelog

All notable changes to `ipnet_cidr` (`Blood-Libs/ipnet-cidr`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy (`error.blood`):** `@derive(Copy, Eq, Show)` `PrefixLenError`,
  `AddrParseKind`, `AddrParseError`, and `FormatError`.
- **IP Address Core (`ip.blood`):** 4-byte `Ipv4Addr` (`bits: u32`), 16-byte `Ipv6Addr`
  (`hi: u64, lo: u64`), and unified `IpAddr` with `std.Ord` & `std.Hash`, strict
  zero-allocation IPv4/IPv6 parsers (matching `ipnet 2.12.3` compression & leading-zero
  rules), RFC 5952 canonical formatters (`format_into`, `push_into`, `to_str`), full
  saturating & bitwise arithmetic, contiguous netmask conversion (`ipv4_mask_to_prefix`,
  `ipv6_mask_to_prefix`, `ip_mask_to_prefix`, `is_valid_netmask`), and RFC 6890 / RFC 6598
  predicates.
- **CIDR Networks & Iterators (`net.blood`):** `Ipv4Net`, `Ipv6Net`, `IpNet` with
  `new`, `new_assert`, `default`, `from_addr`, `with_netmask`, `parse`, `parse_bytes`,
  `parse_with_default_prefix`, `addr`, `prefix_len`, `max_prefix_len`, `netmask`,
  `hostmask`, `network`, `broadcast`, `trunc`, `contains_ip`, `contains_net`, `supernet`,
  `is_sibling`, `is_valid_netmask`, RFC 6890 predicates, `format_into`/`to_str`, and
  zero-allocation `std.Iter` cursors `Ipv4Subnets`, `Ipv6Subnets`, `IpSubnets`,
  `Ipv4AddrRange`, `Ipv6AddrRange`, `IpAddrRange` (with RFC 3021 `/31` semantics,
  double-ended `next_back`, O(1) `nth` / `nth_back`, `min`, `max`, `last`).
- **Route Aggregation (`aggregate.blood`):** `aggregate_v4` / `Ipv4Net.aggregate` (packed
  `u64` radix sort + single-pass merge/emit), `aggregate_v6` / `Ipv6Net.aggregate`, and
  `aggregate` / `IpNet.aggregate` with 100% parity against `ipnet 2.12.3`.
- **Verification Suite:** 55 tests across `ip_tests.blood`, `net_tests.blood`, and
  `aggregate_and_property_tests.blood` covering all upstream `ipnet 2.12.3` edge cases,
  6 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` property tests, and zero-trap
  arbitrary-byte fuzzing.
