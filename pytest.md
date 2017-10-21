# Background

# Writing tests

# Running tests

# Advanced stuff

## My test requires dials_regression
Use the ```dials_regression``` fixture:
```python
def test_only_runs_when_dials_regression_is_present(dials_regression):
  assert dials_regression
```
Simply add an argument named 'dials_regression' to your test function.
When the test is run this is replaced with a string containing the full path to the dials regression directory.
If dials_regression is not present then the test is skipped.

## I need a temporary directory

## My test takes a lot of time
