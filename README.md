# sharp-metric-collector

> Lightweight Python CLI utility (9989e8) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/orbit-lab55/sharp-metric-collector.git
cd sharp-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "echo| delta| cobalt"
metric-collector --verbose
```

## Highlights

- Build `0.8.1` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 orbit-lab55.
