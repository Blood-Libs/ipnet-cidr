# NOTICE

`ipnet_cidr` (`Blood-Libs/ipnet-cidr`) is an independent, clean-room pure Blood
implementation of IPv4/IPv6 CIDR network addressing, subnet iteration, host
enumeration, contiguous netmask validation, and route aggregation.

## Upstream Reference Studied

- **Project:** `krisprice/ipnet` (crate `ipnet` `2.12.3`, 907.2M+ downloads on crates.io)
  - **Repository:** <https://github.com/krisprice/ipnet>
  - **Crates.io `ipnet 2.12.3` VCS SHA (`.cargo_vcs_info.json`):** `2993c8b05f14a72bc7c719059be1bc2117087ac3`
  - **Upstream Git `HEAD` inspected:** `cbf2cda5d652f2478f7e97b4870faba4a3be0f79`
  - **Original Authors / Copyright:** Copyright 2017 Juniper Networks, Inc.; Kris Price (`<kris@krisprice.nz>`) and `ipnet` contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **RFC 4632 (Classless Inter-Domain Routing / CIDR):** IPv4 and IPv6 prefix lengths
  (`0..=32` and `0..=128`), contiguous netmask validation (`with_netmask`,
  `ipv4_mask_to_prefix`, `ipv6_mask_to_prefix`, `ip_mask_to_prefix`), `network`,
  `broadcast`, `netmask`, `hostmask`, `trunc`, `supernet`, `is_sibling`, `contains_ip`,
  `contains_net`, minimal CIDR range decomposition (`Ipv4Subnets`, `Ipv6Subnets`,
  `IpSubnets`), and O(N log N) / radix route aggregation (`aggregate_v4`, `aggregate_v6`,
  `aggregate`).
- **RFC 3021:** Point-to-point `/31` IPv4 host enumeration (`hosts()` includes both
  addresses for `/31` and single host for `/32`, while excluding network and broadcast for
  prefix lengths `< 31`; IPv6 `hosts()` includes all `[network..=broadcast]` addresses).
- **RFC 4291 & RFC 5952:** Strict IPv4 (no leading zeros) and IPv6 parsing (`::`
  compression requiring at least one omitted 16-bit group, mixed-case hex, embedded
  dotted-decimal IPv4 suffixes `::ffff:a.b.c.d`) and canonical RFC 5952 lowercase
  formatting.
- **RFC 6890 & RFC 6598:** Special-purpose IP address and network classification
  (`is_private`, `is_loopback`, `is_link_local`, `is_multicast`, `is_documentation`,
  `is_cgnat`, `is_benchmarking`, `is_global`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
