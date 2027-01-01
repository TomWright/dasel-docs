# del

Deletes values from the document. Each argument selects one or more values to delete, and `del` removes them from the value it is called on.

`del` returns the value it was called on, after the deletion.

#### Syntax

```
del(selector, ...)
```

or chained:

```
<value>.del(selector, ...)
```

#### Arguments

* **selector** (`any`) - Any number of selectors for the values to delete. They are evaluated against the value `del` is called on, the same way as any other function argument.

#### Notes

* `del` changes the document in place, the same as an assignment.
* A selector that returns a list of values, such as [filter](filter.md), [search](search.md) or [recursive descent](../syntax/recursive-descent.md), deletes each value in the list. So does a [spread](../syntax/spread.md).
* Each value is deleted from the key or index it was selected from, not by equality. `del($this[0])` removes the first item and leaves any other items that happen to be equal to it. A value that an earlier assignment copied to another key is only deleted from the key you select, so `{$this..., new: old}.del(old)` renames a key.
* A value held in a [variable](../input-output/variables.md) is looked for in the value `del` is called on. If an assignment left it under more than one key, `del` can't tell which to delete and fails with `held by more than one entry, so select it by its path`.
* Every value is found before any are removed, so `del($this[0], $this[2])` removes the first and third items of the original array.
* Deleting a value also deletes its [comments](../input-output/file-comments.md).
* A selector for a single value that doesn't exist is an error, e.g. a missing key fails with `map key not found`. A filter, search or recursive descent that matches nothing deletes nothing, as does spreading an empty array.
* Only values within the value `del` is called on can be deleted. A value from elsewhere, such as `server.del($root.name)`, or one that isn't part of the document, such as `del(1)`, is an error, as is deleting the value itself with `del($this)`.
* With several documents, such as a multi-document YAML file, `del` runs on each document, and `$root` in its arguments is that document. `del($root.tmp)` deletes `tmp` from each.

{% hint style="info" %}
Like an assignment, a chained call such as `server.del(debug)` returns `server`. Use `--root` to output the whole document. See [Modifying data](../input-output/modifying-data.md).
{% endhint %}

#### Examples

**Delete a key**

```bash
$ echo '{"name": "Tom", "password": "secret", "age": 30}' | dasel -i json 'del(password)'
{
    "name": "Tom",
    "age": 30
}
```

**Delete several values at once**

```bash
$ echo '{"name": "Tom", "password": "secret", "token": "abc"}' | dasel -i json 'del(password, token)'
{
    "name": "Tom"
}
```

**Delete array items by index**

Indexes refer to the original array.

```bash
$ echo '[1, 2, 3, 4]' | dasel -i json 'del($this[0], $this[2])'
[
    2,
    4
]
```

**Delete the items that match a condition**

```bash
$ echo '{"users": [{"name": "Alice", "active": true}, {"name": "Bob", "active": false}, {"name": "Tom", "active": false}]}' \
  | dasel -i json 'del(users.filter(active == false))'
{
    "users": [
        {
            "name": "Alice",
            "active": true
        }
    ]
}
```

**Delete a key wherever it appears**

```bash
$ echo '{"a": {"secret": 1, "b": {"secret": 2, "c": 3}}}' | dasel -i json 'del(..secret)'
{
    "a": {
        "b": {
            "c": 3
        }
    }
}
```

`del(search($key == "secret"))` gives the same result.

**Delete from a nested value**

Without `--root`, the output is the value `del` was called on:

```bash
$ echo '{"server": {"host": "localhost", "debug": true}, "name": "app"}' | dasel -i json 'server.del(debug)'
{
    "host": "localhost"
}
```

With `--root`, the output is the whole document:

```bash
$ echo '{"server": {"host": "localhost", "debug": true}, "name": "app"}' | dasel -i json --root 'server.del(debug)'
{
    "server": {
        "host": "localhost"
    },
    "name": "app"
}
```

**Delete a key from every item**

```bash
$ echo '{"users": [{"name": "Alice", "password": "x"}, {"name": "Bob", "password": "y"}]}' \
  | dasel -i json --root 'users.each(del(password))'
{
    "users": [
        {
            "name": "Alice"
        },
        {
            "name": "Bob"
        }
    ]
}
```

**Delete a key only if it exists**

```bash
$ echo '{"a": 1}' | dasel -i json 'if (has("b")) { del(b) } else { $this }'
{
    "a": 1
}
```

**Comments are deleted with their values**

```bash
$ printf '# App config\nname: app # the app name\n# Turn on debug logging\ndebug: true\nport: 8080\n' \
  | dasel -i yaml 'del(debug)'
# App config
name: app # the app name
port: 8080
```
