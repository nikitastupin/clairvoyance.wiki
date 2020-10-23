## `oracle.py`

This module contains code for creating schema. There are two main types of functions:
* Those starting with `probe_` perform HTTP request, do basic response analysis and call functions starting with `get_`.
* Functions with `get_` in turn works offline and tries to extract valid fields / args / ... from error messages.

`clairvoyance()` function used to manage the process of step-by-step schema construction (`probe_*` and `get_*` functions).

## `graphql.py`

This module contains classes for various GraphQL concepts such as `Schema`, `Type`, `Field`, `InputValue`, `TypeRef`. Each of them has methods for converting to / from JSON.

There is also `Config` class which holds GraphQL endpoint configuration (e.g. URL, headers, bucket size).