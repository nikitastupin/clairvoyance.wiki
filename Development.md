# Testing

To run unit tests:

```
$ cd clairvoyance
$ python3 -m unittest tests/*_test.py
```

# How clairvoyance works?

Since we're trying to obtain valid schema it's good to know what essential components each valid schema has. Pick a schema of your choice and look at top-level keys.

```
$ cat schema.json | jq '.data.__schema | keys'
[
  "directives",
  "mutationType",
  "queryType",
  "subscriptionType",
  "types"
]
```

We can skip `directives` for now, as well as `mutationType`, `queryType` and `subscriptionType` because they are simple `{"name": "Root"}` dictionaries where `Root` can be obtained by `__typename` field.

The interesting part is `types` key. Let's take a closer look at it. It's an array each element of which is following.

```
$ cat schema.json | jq '.data.__schema.types[0] | keys'
[
  "description",
  "enumValues",
  "fields",
  "inputFields",
  "interfaces",
  "kind",
  "name",
  "possibleTypes"
]
```

Most important keys are `name`, `kind`, `fields` and `inputFields`. `enumValues` and `possibleTypes` are important too but they aren't supported by clairvoyance yet. `description` and `interfaces` aren't so important and probably hard to obtain.

...

## [Apollo Server](https://github.com/apollographql/apollo-server) / [graphql-js](https://github.com/graphql/graphql-js) "features"

Let's assume that we have Apollo Server as our target and introspection is disabled. What "features" of Apollo Server can we use in order to obtain schema?

_Please note that examples shown on fields but same techniques apply to arguments as well._

### Suggestions

If we supply invalid field which is similar to valid field, underlying graphql-js library will kindly give us list of suggestions with valid fields.

```
POST / HTTP/1.1
Host: localhost:64148
Content-Type: application/json
Content-Length: 21

{"query": "{ star }"}
```

```
HTTP/1.1 400 Bad Request
...
Keep-Alive: timeout=5

{"errors":[{"message":"Cannot query field \"star\" on type \"Root\". Did you mean \"starship\"?","locations":[{"line":1,"column":3}]}]}
```

More information about this behaviour can be found in [How apollo-server suggestions works?](https://github.com/nikitastupin/clairvoyance/issues/2) issue.

### Valid fields cause specific errors or do not cause errors at all 

```
POST / HTTP/1.1
Host: localhost:64148
Content-Type: application/json
Content-Length: 29

{"query": "{ vehicle }"}
```

```
HTTP/1.1 400 Bad Request
...
Keep-Alive: timeout=5

{"errors":[{"message":"Field \"vehicle\" of type \"Vehicle\" must have a selection of subfields. Did you mean \"vehicle { ... }\"?","locations":[{"line":1,"column":3}]}]}
```

So we can understand if field is valid even without suggestions.

### We don't need valid arguments

`film` field requires `id` or `filmID` to be provided.

```
POST / HTTP/1.1
...
Content-Length: 26

{"query": "{ film {id} }"}
```

```
HTTP/1.1 200 OK
...
Keep-Alive: timeout=5

{"errors":[{"message":"must provide id or filmID","locations":[{"line":1,"column":3}],"path":["film"]}],"data":{"film":null}}
```

However it doesn't matter in case of obtaining field name and type because Apollo Server / graphql-js kindly generates error messages for `film`'s fields even without valid arguments.

```
POST / HTTP/1.1
...
Content-Length: 30

{"query": "{ film { titl } }"}
```

```
HTTP/1.1 400 Bad Request
...
Keep-Alive: timeout=5

{"errors":[{"message":"Cannot query field \"titl\" on type \"Film\". Did you mean \"title\"?","locations":[{"line":1,"column":10}]}]}
```

### Supplying multiple fields

If we supply multiple fields, we'll get error for each field.

```
POST / HTTP/1.1
Host: localhost:64148
Content-Type: application/json
Content-Length: 27

{"query": "{ star spice }"}
```

```
HTTP/1.1 400 Bad Request
...
Keep-Alive: timeout=5

{"errors":[{"message":"Cannot query field \"star\" on type \"Root\". Did you mean \"starship\"?","locations":[{"line":1,"column":3}]},{"message":"Cannot query field \"spice\" on type \"Root\". Did you mean \"species\"?","locations":[{"line":1,"column":8}]}]}
```

This allows us to speed up the process of probing for fields and arguments (up to several thousand words per second with single thread). 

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