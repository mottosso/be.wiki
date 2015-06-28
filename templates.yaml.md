Templates define a directory layout for each item in your inventory.

**see also**

- [[binding|templates-101#binding]]

**origin**

Templates are plain Python strings passed to the unmodified Python [`"".template()`][1] function.

[1]: https://docs.python.org/2/library/string.html#formatstrings

**syntax**

```yaml
name: pattern
```

**example**

```yaml
asset: "{cwd}/{0}/assets/{1}/{2}"
shot: "{cwd}/{0}/film/{1}/{2}"
```

**pre-defined replacement fields**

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

**user-defined replacement fields**

Any environment variables prefixed `BE_` is available as a replacement field, such as `BE_MYVARIABLE`.

```yaml
mytemplate: "{cwd}/{myvariable}/{0}"
```

The user-defined variable is stripped of it's `BE_`-prefix, and cast to lowercase.

This behaviour also applies to any of `be`'s internal variables, such as `BE_TEMPDIR`, except `BE_DEVELOPMENTDIR` as that would cause a cyclic dependency.

**references**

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