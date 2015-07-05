### supported shells

| Shell      | Custom environment | Exit    |Tab completion
|------------|--------------------|---------|---------------
| bash       | [[Yes]]            | [[Yes]] | [[Yes]]
| cmd.exe    | [[Yes]]            | [[Yes]] | [[No]]
| clink      | [[Yes]]            | [[Yes]] | [[No]]
| powershell | [[Yes]]            | [[Yes]] | [[No]]
| git bash   | [[Yes]]            | [[Yes]] | [[No]]
| cygwin bash| [[Yes]]            | [[Yes]] | [[No]]

<br>
<br>
<br>

### tab completion

In shells that support tab-completion, you can run `be activate` to enter into an environment in which tab-completion support has been enabled.

To permanently enable tab completion, source the corresponding script for your shell.

**currently supported shells**

- **bash**: `be/_autocomplete.sh`

Tab-completion enables you to list any item accessible to you from be, including projects, items in your inventory, and listing of arbitrary portions of an item's template.

**usage**

```bash
$ be activate
$ be in [TAB][TAB]
hulk spiderman superman
$ be in spid[TAB][TAB]
$ be in spiderman
$ be in spiderman [TAB][TAB]
peter mjay seq01 seq02
$ be in spiderman seq01 [TAB][TAB]
1000 2000 3000
$ be in spiderman seq01 1000 [TAB][TAB]
animation rigging modeling
$ be in spiderman seq01 1000 animation --enter
$
```

- [More](https://gist.github.com/mottosso/275ce5bd69c74e966d6a)