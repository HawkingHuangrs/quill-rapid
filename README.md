# quill-rapid

![CI](https://img.shields.io/github/actions/workflow/status/HawkingHuangrs/quill-rapid/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/HawkingHuangrs/quill-rapid?color=blue) ![Version](https://img.shields.io/badge/version-0.4.6-green)

quill-rapid is a terminal-first tool for batch text operations. It reads input files, processes each line with configurable rules (trim whitespace, uppercase, add line numbers), and outputs results to a file or stdout. Built with Click for argument parsing and Rich for colored output.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Full type annotations with mypy/pyright compatibility
- Cross-platform: tested on Linux, macOS, and Windows
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Pytest test suite with coverage for core processing logic
- YAML configuration file support for reusable processing pipelines
- Rich terminal output with colored, structured formatting and progress indicators
- Stdin support for piping: `cat data.txt | quill-rapid --output -`

## Philosophy

quill-rapid was built with the following principles:

- **Simplicity**: Minimal dependencies, clear code, easy to understand and modify
- **Correctness**: Comprehensive tests, type safety, and proper error handling
- **Performance**: Efficient algorithms, minimal overhead, fast startup
- **Maintainability**: Clean structure, documentation, and consistent code style

The goal is to provide a solid foundation that you can build upon, not a black box you have to work around.

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install quill-rapid
# or
pipx install quill-rapid
# or from source
git clone https://github.com/HawkingHuangrs/quill-rapid.git
cd quill-rapid && pip install -e .
```

## Usage

```bash
# Process a file with default settings
quill-rapid --input data.txt --output result.txt

# Use a YAML config file and verbose logging
quill-rapid --config config.yaml --verbose

# Pipe from stdin
cat data.txt | quill-rapid --output -

# Show help and version
quill-rapid --help
quill-rapid --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
quill-rapid/
├── src/quill_rapid/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 omar kim.
