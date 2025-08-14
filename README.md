# The Phantom Prompter

A Rust-based command-line application that combines asynchronous programming, networking, data serialization, randomness, and colorful terminal output to create mysterious, unpredictable, and often eerie interactions.  
Whether you’re fetching cryptic messages from the web, generating random prompts, or displaying them in vivid colors, **The Phantom Prompter** is designed to keep you on your toes.

---

## Table of Contents
- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)
- [Features](#features)
- [Dependencies](#dependencies)
---

## Introduction
**The Phantom Prompter** is built with Rust 2024 edition and leverages async capabilities via [Tokio](https://tokio.rs/) for efficient concurrency.  
It integrates with external APIs using [Reqwest](https://docs.rs/reqwest/) (with Rustls TLS), supports JSON parsing with [Serde](https://serde.rs/), and introduces unpredictability with the `rand` crate.  
Errors are handled gracefully using [anyhow](https://docs.rs/anyhow/), and terminal output is brought to life with [owo-colors](https://docs.rs/owo-colors/).

Think of it as a phantom muse: it fetches or generates text prompts and delivers them in hauntingly vivid colors.

---

## Installation
### Prerequisites
- [Rust](https://www.rust-lang.org/tools/install) (edition 2024 or newer)
- Cargo (comes with Rust)

### Build
```bash
git clone <repo-url>
cd horror
cargo build --release
```

---

### Usage

```bash
cargo run
```

### Features

- Asynchronous runtime with Tokio for efficient multitasking
- Fetches remote data via Request
- Parses and generates JSON with Serde
- Adds unpredictability using Rand
- Colorized and styled output via owo-colors
- Robust error handling with anyhow

  ---

  ### Dependencies

  ```toml
  tokio = { version = "1", features = ["full"] }
  reqwest = { version = "0.11", features = ["json", "rustls-tls"] }
  serde = { version = "1", features = ["derive"] }
  serde_json = "1.0"
  rand = "0.8"
  anyhow = "1.0"
  owo-colors = "3"
  ```

