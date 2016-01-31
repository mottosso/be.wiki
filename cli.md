### supported shells

|                    | bash     | cmd.exe | clink  | powershell | git bash  | cygwin
|:-------------------|:--------:|:-------:|:------:|:----------:|:---------:|:----------
| Custom environment | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][n]    | ![][y]
| Enter/Exit         | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][n]    | ![][y]
| Tab completion     | ![][y]   | ![][n]  | ![][n] | ![][n]     | ![][n]    | ![][n]
| List projects      | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][y]    | ![][y]
| List inventory     | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][y]    | ![][y]
| List template      | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][y]    | ![][y]
| Download preset    | ![][y]   | ![][y]  | ![][y] | ![][y]     | ![][y]    | ![][y]

On Windows, the most supported version of **bash** is [MSYS2](https://msys2.github.io/).

[y]: https://cloud.githubusercontent.com/assets/2152766/8511654/02a739e8-231b-11e5-8cb4-d528a7debd62.png
[n]: https://cloud.githubusercontent.com/assets/2152766/8511657/14180464-231b-11e5-9655-00504f5fc1f0.png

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