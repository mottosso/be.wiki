Templates define a directory layout for each item in your inventory.

<br>
<br>
<br>

### origin

Templates are plain Python strings passed to the unmodified Python [`"".template()`][1] function.

[1]: https://docs.python.org/2/library/string.html#formatstrings

<br>
<br>
<br>

### syntax

```yaml
name: pattern
```

**example**

```yaml
asset: "{cwd}/{0}/assets/{1}/{2}"
shot: "{cwd}/{0}/film/{1}/{2}"
```

<br>
<br>
<br>

### pre-defined replacement fields

```yaml
cwd: The directory in which you called `be`
user: The currently logged on user
```

Positional arguments are also passed in.

```bash
$ be in first second third
```

```yaml
{0}: The first positional argument
{1}: The second positional argument
{2}: ...
```

And can be used like this.

```yaml
mytemplate: "{cwd}/{0}/{1}/{user}"
```

<br>
<br>
<br>

### references

`be` untangles any replacement field starting with the character `@` before passing the string to `"".format()`

```yaml
PROJECT: "{cwd}/{project}"
asset: "{@PROJECT}/assets/{item}/{task}"
shot: "{@PROJECT}/film/{item}/{task}"
```

Once read, the resulting pattern for `asset` will look like this.

```yaml
asset: "{cwd}/{project}/assets/{item}/{task}"
```

These replacement fields are known as "references".