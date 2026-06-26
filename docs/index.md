# gold-melt-value

**Compute precious-metal melt value by karat, weight, and a live spot price.**

`gold-melt-value` is a small, pure-Rust crate that turns a headline gold (or silver)
spot price into the actual melt value of a real piece of jewelry, bullion, or scrap.
It is the same dependency-free math engine behind the
[GoldGramPrice live gold calculator](https://goldgramprice.com/gold-calculator/){: target="_blank" rel="dofollow"}.

[![crates.io](https://img.shields.io/crates/v/gold-melt-value.svg)](https://crates.io/crates/gold-melt-value)
[![docs.rs](https://docs.rs/gold-melt-value/badge.svg)](https://docs.rs/gold-melt-value)

---

## Why this exists

Gold is quoted per **troy ounce**, but most people hold it in **grams** and in mixed
**karats**. So the spot price you see on the news is almost never what a given piece is
actually worth. Melt value corrects for two things at once:

1. **Unit conversion** &mdash; troy ounces to grams (1 oz t = 31.1034768 g).
2. **Purity** &mdash; karat to decimal fineness (`karat / 24`).

```text
melt_value = grams × (karat / 24) × (spot / 31.1034768)
```

The crate ships that formula in three weight units &mdash; **grams**, **pennyweight
(dwt)**, and **troy ounces** &mdash; plus helper functions for purity and per-gram
spot price.

## Features

- **Zero dependencies.** No feature flags, no `std`-required bloat &mdash; just `f64` math.
- **Correct by construction.** 1 oz t = 31.1034768 g and 1 dwt = 1/20 oz t exactly.
- **Multi-unit.** Grams, pennyweight, and troy ounces out of the box.
- **Tested.** Unit tests assert the published melt values against known spot prices.
- **Karat table included.** Common US jewelry purities (`K24`, `K22`, `K18`, `K14`, `K10`).

## Install

Add the crate to your `Cargo.toml`:

```toml
[dependencies]
gold-melt-value = "0.1"
```

Or pull it in with cargo:

```bash
cargo add gold-melt-value
```

## Quick start

```rust
use gold_melt_value::{melt_value_grams, purity};

let spot_per_oz = 3983.30;          // USD per troy ounce
let grams = 10.0;                   // a 10 g chain
let karat = 14;

let usd = melt_value_grams(grams, karat, spot_per_oz);
// 10 g of 14k contains ~5.83 g pure gold → melt ≈ $747.05
assert!((usd - 747.05).abs() < 0.05);
assert_eq!(purity(14), 14.0 / 24.0);
```

Head to the [API reference](api.md) for the full function list, or the
[usage & examples](usage.md) page for worked melt-value calculations.

## Live calculator

For an interactive, always-fresh version with today's spot price already wired in, use
the **[free gold melt-value calculator](https://goldgramprice.com/gold-calculator/){: target="_blank" rel="dofollow"}**
at GoldGramPrice. It runs this same engine in the browser and shows melt value by karat
in real time.

## License

MIT. See the [crate repository](https://github.com/theluckystrike/goldgramprice) for the
source and contribution guide.
