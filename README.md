# lite-log-tailer

> Lightweight Python CLI utility (45dcf1) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/lena-long-eng/lite-log-tailer.git
cd lite-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "orbit; amber; nord"
log-tailer --verbose
```

## Highlights

- Build `0.2.5` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 lena-long-eng.
