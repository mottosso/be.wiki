### be.yaml

The per-project configuration of `be`.

```yaml
# be config

# be stores information in environment variables.
# Here you can remap to where this information goes.
redirect:
    BE_PROJECT: MYPROJECT
    BE_ITEM: MYITEM
    BE_TYPE: MYTYPE
    BE_PROJECTROOT: MYPROJECTROOT
    BE_PROJECTSROOT: MYPROJECTSROOT
    BE_DEVELOPMENTDIR: MYDEVELOPMENTDIR
    BE_SCRIPT: MYSCRIPT

# Provide a series of commands to be run
# upon entering a project.
script:
- echo "Welcome to $BE_PROJECT, $BE_USER"

# Provide a series of Python statements
# to be run upon entering a project.
# Note: these commands are run *before* script
# and *before* entering the sub-shell.
python:
- print "Hello from Python!"
```

<br>
<br>
<br>

### templates.yaml

[[templates]] define a directory layout for each item in your [[inventory]].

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

<br>
<br>
<br>

### inventory.yaml

The items of a project.

**syntax**

```yaml
template:
- item
```

**example**

```yaml
asset:
- ben
- jerry
- bob

shot:
- 1000
- 2000

abc:
- custom
- template
```

<br>
<br>
<br>

### environment variables

```yaml
BE_PROJECT (str): Name of current project
BE_ITEM (str): Name of current item
BE_TYPE (str): Family of current item
BE_DEVELOPMENTDIR (str): Absolute path to current development directory
BE_PROJECTROOT (str): Absolute path to current project
BE_PROJECTSROOT (str): Absolute path to where projects are located
BE_ACTIVE (bool): In an active environment
```

<br>
<br>
<br>

### extended preset access

By default, `be` provides access to presets up to 40 times per hour. If you need more access than that, you'll need to provide `be` with a [GitHub username and token](https://github.com/settings/tokens).

Once you have it, store it in your environment, for example.

```bash
$ export BE_GITHUB_USERAME=mottosso
$ export BE_GITHUB_API_TOKEN=0x4535061030xf0350gt03
```

`be` will now use this token for any requests it makes for presets.

<br>
<br>
<br>

### custom preset directory

`be` stores presets locally under `~/.be/presets`, but you can override this by storing an absolute path in the `BE_PRESETSDIR` environment variable.

```bash
$ export BE_PRESETSDIR=/server/be/presets
```

This way, presets can be shared amongst individual workstations across a network.