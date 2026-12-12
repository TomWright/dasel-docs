# Read/Write formats

Dasel supports a number of file formats out of the box.

Formats with comments keep them when reading, writing and converting. See [Comments in files](file-comments.md).

| Format | Read                 | Write                | Comments             | Notes                                                                                                                                                                                    |
| ------ | -------------------- | -------------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| json   | :white\_check\_mark: | :white\_check\_mark: | :x:                  |                                                                                                                                                                                          |
| yaml   | :white\_check\_mark: | :white\_check\_mark: | :white\_check\_mark: |                                                                                                                                                                                          |
| hcl    | :white\_check\_mark: | :white\_check\_mark: | :white\_check\_mark: | [Flags available.](read-writer-flags.md#hcl)                                                                                                                                             |
| csv    | :white\_check\_mark: | :white\_check\_mark: | :x:                  | <p><a href="read-writer-flags.md#csv">Flags available.</a><br>All values read/written as strings.</p>                                                                                    |
| toml   | :grey\_question:     | :grey\_question:     | :white\_check\_mark: | <p>Generally working.<br>Keys keep their order, with plain keys written before tables.</p>                                                                                                                                      |
| xml    | :white\_check\_mark: | :white\_check\_mark: | :white\_check\_mark: | <p><a href="read-writer-flags.md#xml">Flags available.</a><br>Attribute names are prefixed with a <code>-</code> and should be accessed using <a href="../functions/get.md">get</a>.</p> |
| ini    | :white\_check\_mark: | :white\_check\_mark: | :white\_check\_mark: | Limited to basic sections + key values.                                                                                                                                                  |
| kdl    | :white\_check\_mark: | :white\_check\_mark: | :white\_check\_mark: | <p><a href="read-writer-flags.md#kdl">Flags available.</a><br>Supports both v1 and v2 syntax. See <a href="kdl.md">KDL format</a> for data model details.</p>                            |
| dasel  | :white\_check\_mark: | :x:                  | :x:                  | This is not a real format, but instead allows dasel literals to be parsed on input strings.                                                                                              |
| plain  | :x:                  | :white\_check\_mark: | :x:                  | Writes scalar values as plain strings without any quotes.                                                                                                                                |
