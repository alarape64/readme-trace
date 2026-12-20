# Contributing to readme-trace

Install the project in a Python 3.10+ virtual environment and run the checks from the repository root.

```sh
python -m pip install -e .
python -m unittest discover -s tests -v
readme-trace --tracked .
```

For a false positive, open an issue with the smallest Markdown snippet that reproduces it, the relevant filenames with exact capitalisation, the command, and the expected output. Use sample paths and remove private information.

For a change, add a temporary-directory regression case in [the test suite](tests/test_trace.py). Keep checks offline and preserve the [CLI exit codes](README.md#check-another-project). Include the failing example and the fix in your pull request.
