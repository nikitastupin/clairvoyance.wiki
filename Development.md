# Testing

To run unit tests:

```
$ cd clairvoyance
$ python3 -m unittest tests/*_test.py
```

# Modules description

### `__main__.py`

This module contains code needed for running clairvoyance from command line (e.g. `python3 -m clairvoyance`).

As of 24 Oct 2020 it also contains code for running [`clairvoyance()`](https://github.com/nikitastupin/clairvoyance/blob/7e4f056542e6a50b7cb8b8316238ea00ff806e7a/clairvoyance/oracle.py#L400) on each of types. This part should be moved to `oracle.py` or another module.

### `oracle.py`

This module contains code for creating schema. There are two main types of functions:
* Those starting with `probe_` perform HTTP request, do basic response analysis and call functions starting with `get_`.
* Functions with `get_` in turn works offline and tries to extract valid fields / args / ... from error messages.

`clairvoyance()` function used to manage the process of step-by-step schema construction (`probe_*` and `get_*` functions).

### `graphql.py`

This module contains classes for various GraphQL concepts such as `Schema`, `Type`, `Field`, `InputValue`, `TypeRef`. Each of them has methods for converting to / from JSON.

There is also `Config` class which holds GraphQL endpoint configuration (e.g. URL, headers, bucket size).