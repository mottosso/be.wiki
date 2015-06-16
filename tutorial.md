`be` builds upon the simple philosophy that rather than first creating content and *then* deciding how and where to store it, the decision is made up-front. Therefore, a typical use of `be` might looks something like this.

```bash
$ be in nike/shot1/animation
```

At which point your environment and current working directory have been "set-up" according to the given "task" (we'll talk more about what set-up means a little later), in this case for **animation** on **shot1** for the project **nike**, ready for a follow-up command to launch your digital content creation application.

```bash
$ maya
```

<br>
<br>
<br>

### getting started

```bash
$ be new ad --name nike
"nike" created
```

`new` is a subcommand of `be` which creates a given project based on a *preset*. We will take a closer look at presets a little later, but for now the only thing you need to know is that a project called "nike" has been created and is ready to be customised.

The first time you start a project using a new preset, `be` to go look for it amongst [available presets online](https://github.com/abstractfactory/be-presets). The preset is then [[stored locally|preset]] so that you only ever have to find it once.

<br>
<br>
<br>

### customising

`be` establishes an environment and directory structure by way of configuration files and any new project must contain at least two of them - an inventory and a template. The inventory contains all items, often referred to as "assets", that are to be part of the project and the template specifies their directory layout.

**inventory.yaml**

```yaml
asset:
- myasset

shot:
- shot1
- shot2
```

Inside your `inventory.yaml` you will find that there are already a few items defined. Adjust these to your liking. The top-most items, `asset` and `shot` in this case, are their corresponding templates.

**templates.yaml**

```yaml
asset: "{cwd}/{project}/assets/{item}/{type}"
shot: "{cwd}/{project}/shots/{item}"
```

This cryptic mess is called "templates". Each "token" - i.e. the string within curly-brackets `{` and `}` - are special keywords to `be`. `be` assigns values to each token and together they form a context-sensitive directory layout for any of the items in your inventory.

For example, to start working on an item from our newly created project, we could say.

```bash
$ be in nike/shot1/animation
No development directory found. Create? [Y/n]: y
```

Answering yes will cause `be` to "fill in" a template with the information available to it, most prominently the information you provided, in this case `nike`, `shot1` and `animation` which in this exact order means:

```yaml
project: nike
item: shot1
type: animation
```

`be` also provides values for some additional tokens.

```yaml
cwd: The directory in which you called `be`
user: The currently logged on user
```