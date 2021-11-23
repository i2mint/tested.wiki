
# I want to ignore doctests of a folder (or more complex conditions)

Doing a `pytest ... --ignore IGNORE_THIS --doctest-modules -v TEST_THIS` will ignore tests in `IGNORE_THIS` but 
will still include doctests therein.

To ignore doctests, or implement more complex ignore conditions for doctests and tests alike, use 
[pytest_ignore_collect](https://docs.pytest.org/en/6.2.x/reference.html#pytest.hookspec.pytest_ignore_collect).

Put your custom defined `pytest_ignore_collect` function in a `conftest.py` file at the project root 
(not the same level as the first `__init__.py`; the level above that!).

For example, this ignores doctests and tests in any file below `.../taped/scrap/`:

```python
import os
import pathlib

def pytest_ignore_collect(path):
    root_dir = pathlib.Path(__file__).parent.resolve()
    scrap_dir = pathlib.PurePath(root_dir, 'taped', 'scrap')
    return str(scrap_dir) in str(path)
```