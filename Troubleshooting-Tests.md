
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


def pytest_ignore_collect(path, ignore=('scrap', 'examples')):
    this_dir = pathlib.Path(__file__)
    root_dir = this_dir.parent.resolve()
    project_name = root_dir.name
    ignore_dirs = [
        pathlib.PurePath(root_dir, project_name, ignore_dir) for ignore_dir in ignore
    ]
    return any(str(ignore_dir) in str(path) for ignore_dir in ignore_dirs)
```

# During CI, test fails because of a `ModuleNotFound` or `ImportError`

Maybe it's because the dependencies weren't installed in the first place?

See: https://github.com/i2mint/isee/issues/13

Currently, if something fails in dependencies installations, the user only sees it during "tests". 

For example, we see that tests fail, look into it and see this:

![image](https://user-images.githubusercontent.com/1906276/142953459-5368084f-7c84-47ba-bad2-877c0ababa85.png)

Yet also see this:

![image](https://user-images.githubusercontent.com/1906276/142953536-324433dd-c158-4dc1-8d3a-b1d2607834d1.png)

And this:

![image](https://user-images.githubusercontent.com/1906276/142953570-a5b042e9-a68e-41fa-a816-67868fd77a48.png)

The actual source of the problem was:

![image](https://user-images.githubusercontent.com/1906276/142953625-2190226c-cf38-4572-a211-c88ea34fd3a4.png)

Instead of failing during tests, if installation had problems, it should fail closer to where the problem was.

It has been proposed to make `install_requires` checks `pip.main(['install'] + pkgs)` and raises an error if `!=0`. 

