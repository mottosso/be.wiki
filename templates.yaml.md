Templates define a directory layout for each item in your inventory.

**syntax**

```yaml
name: pattern
```

**example**

```yaml
asset: "{cwd}/{project}/assets/{item}/{task}"
shot: "{cwd}/{project}/film/{item}/{task}"
```

**tokens**

Also called "replacement fields", these are the available tokens in a template.

```yaml
project: The specified project
item: The specified item
task: The specified task
cwd: The directory in which you called `be`
user: The currently logged on user
```

**references**

Using the `@` character causes the templating engine to go look for an existing name within `templates.yaml`.

```yaml
PROJECT: "{cwd}/{project}"
asset: "{@PROJECT}/assets/{item}/{task}"
shot: "{@PROJECT}/film/{item}/{task}"
```

Once read, the resulting pattern for `asset` will look like this.

```yaml
asset: "{cwd}/{project}/assets/{item}/{task}"
```