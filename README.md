# sherri-allenhjzt-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sherri_allenhjzt_kit.cli --help
```

```python
from sherri_allenhjzt_kit.core import SherriAllenhjztTool

tool = SherriAllenhjztTool()
print(tool)
```

## Layout

```
sherri_allenhjzt_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sherri-allenhjzt
