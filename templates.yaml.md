### templates.yaml

Templates define a directory layout for each item in your inventory.

**syntax**

```yaml
name: pattern
```

**example**

```yaml
asset: "{cwd}/{project}/assets/{item}/{type}"
shot: "{cwd}/{project}/film/{item}/{type}"
```

**tokens**

These are the available tokens in a template.

```yaml
project: The specified project
item: The specified item
type: The specified type
cwd: The directory in which you called `be`
user: The currently logged on user
```

**references**

Using the `@` character causes the templating engine to go look for an existing name within `templates.yaml`.

```yaml
PROJECT: "{cwd}/{project}"
asset: "{@PROJECT}/assets/{item}/{type}"
shot: "{@PROJECT}/film/{item}/{type}"
```

Once read, the resulting pattern for `asset` will look like this.

```yaml
asset: "{cwd}/{project}/assets/{item}/{type}"
```