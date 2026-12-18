# Chartlets 

[![CI](https://github.com/bcdev/chartlets/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/bcdev/chartlets/actions/workflows/backend-ci.yml)
[![codecov](https://codecov.io/gh/bcdev/chartlets/graph/badge.svg?token=zJBPMFvnpg&flag=backend)](https://codecov.io/gh/bcdev/chartlets)
[![PyPI](https://img.shields.io/pypi/v/chartlets)](https://pypi.org/project/chartlets/)
[![black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Chartlets is a software framework that allows websites developed with
React to be extended by server-side widgets programmed in Python or other
programming languages. 

This is the **Python backend library** of the framework.

For details refer to the [documentation](https://bcdev.github.io/chartlets/).

## Python development

Install [Pixi](https://pixi.sh/latest/installation/), then enter `chartlets.py`
from the repository root and set up the environment:

```bash
cd chartlets.py
pixi install
pixi run checks
pixi run tests
```

Pixi installs the Python backend in editable mode, along with development,
demo, and documentation dependencies. The committed `pixi.lock` fixes the
resolved versions for Linux, Windows, and macOS (Intel and Apple Silicon).

| Task | Purpose                                                              |
| --- |----------------------------------------------------------------------|
| `pixi run tests` | Run Python unit tests and write `coverage.xml`, as in CI             |
| `pixi run coverage` | Run Python tests and show coverage in the terminal                   |
| `pixi run checks` | Run the same Flake8 checks as CI                                     |
| `pixi run check-errors` | Fail on Python syntax errors and undefined names                     |
| `pixi run check-style` | Report other Flake8 findings without failing                         |
| `pixi run format` | Format Python library, tests, and demo with Black                    |
| `pixi run demo` | Start the Python demo server                                         |
| `pixi run doc-serve` | Serve the documentation locally |
| `pixi run doc-build` | Build the documentation |
| `pixi run doc-deploy` | Publish the documentation to GitHub Pages |

`checks` runs both `check-errors` and `check-style`, preserving the existing
CI policy. They check the Python library, tests, and demo without scanning
the Pixi environments.
