# atlastiffanyjbpe-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m atlastiffanyjbpe_kit.cli --help
```

```python
from atlastiffanyjbpe_kit.core import AtlastiffanyjbpeTool

tool = AtlastiffanyjbpeTool()
print(tool)
```

## Layout

```
atlastiffanyjbpe_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 atlastiffanyjbpe
