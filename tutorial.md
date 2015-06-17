`be` helps developers help their artists.

It takes a naive approach to content creation and flips it upside down. Rather than first creating and *then* deciding on how and where to store things, the decision is made up-front.

A typical use of `be` might looks something like this.

```bash
$ be in spiderman/shot1/animation
```

At which point you are `in` the project `spiderman`, ready to work on `animation` for `shot1`.

A follow up to this command typically involves launching the software you intend on using for this task.

```bash
$ photoshop
```

<br>
<br>
<br>

### introduction

Artists don't like to mess about with technicalities and convention. But developers depend on it.

`be` helps developers by allowing artists to transparently embed information about the task they are about to perform. Developers can then use this information to build tools that know of the artists intentions; i.e. tools that are sensitive to the current context.

It allows tools to ask questions typically only accessible to the artist him/herself.

- Where do I save my files?
- What is the current project?
- What is the asset I'm working on?
- For which task am I working on this asset?

The benefits, in short.

`be` allows developers to:

- define a project directory structure up-front
- decide what information to make available in an environment per-project
- develop context-sensitive tools that harnesses this environment

`be` allows artists to:

- not worry about where to save files
- get started quickly using pre-formatted directory layouts
- use the context-sensitive tools developed for their environment

<br>
<br>
<br>

### getting started

From an artist's perspective, getting started on new projects is also made easier.

```bash
$ be new tutorial-project
"evasive_cactus" created
```

Following this command, `be` goes out looking on the internet for project presets matching the term "tutorial-project" and creates a project using it.

Presets are tiny collections of `be` configuration files that artists and developers build together and then reuse across similar projects. They can also be shared with the world via the [`be` hub](https://github.com/mottosso/be-presets), a central repository of available presets, which is also where [`tutorial-project`](https://github.com/mottosso/be-tutorial-project) comes from.

Once complete, it will have created a new directory `evasive_cactus` within your current working directory and applied the preset for you to customise.

```bash
▾ evasive_cactus/
    templates.yaml
    inventory.yaml
```

Not given a particular name, `be` makes one up. Here's how you give it a specific name.

```bash
$ be new tutorial-project --name myproject
```

<br>
<br>
<br>

### project configuration

These two files are the absolute minimum for any project. The inventory represents all items - also known as "assets" - that are part of a project whereas the template specifies their directory layout on disk.

Let's have a look inside `inventory.yaml`.

```bash
$ cd nike
$ cat inventory.yaml
asset:
- myasset

shot:
- shot1
- shot2
```

The preset comes with a few items already defined. Feel free to adjust these to your liking. The top-most keys, `asset` and `shot`, specify which "template" an item adheres to.


```bash
$ cat templates.yaml
asset: "{cwd}/{project}/assets/{item}/{type}"
shot: "{cwd}/{project}/shots/{item}/{type}"
```

Each item is then matched to a corresponding template. A template is a string of "tokens" - that is, a name surrounded by curly-brackets `{` and `}`. Each token is assigned a unique value at run-time based on the task you specify.

<br>
<br>
<br>

### entering a project

```bash
$ be in nike/shot1/animation
```

Following this command, `be` will attempt to enter `nike` for the given task, in this case `animation` for `shot1`. As this is our first time entering this task, `be` will ask to create a "development directory". That is, a directory for you to save your files.

```bash
No development directory found. Create? [Y/n]: y
```

The development directory is then created according to the corresponding template, each token replaced by an actual value relative the task.

This is what the template for `shot1` looks like.

```yaml
# before
shot: "{cwd}/{project}/shots/{item}/{type}"

# after
shot: "/projects/nike/shots/shot1/animation"
```

These are the values `be` uses to fill the template in.

```yaml
project: The specified project
item: The specified item
type: The specified type
cwd: The directory in which you called `be`
user: The currently logged on user
```

<br>
<br>
<br>

### environment

When entering a project, `be` does two things. One of which is to apply a number of environment variables to the current command-line session.

```bash
$ be dump
ACTIVE=true
DEVELOPMENTDIR=/projects/nike/shots/shot1/animat
ion
ITEM=shot1
PROJECT=nike
PROJECTROOT=/projects/nike
PROJECTSROOT=/projects
TYPE=animation
```

```yaml
BE_PROJECT (str): Name of current project
BE_ITEM (str): Name of current item
BE_TYPE (str): Family of current item
BE_DEVELOPMENTDIR (str): Absolute path to current development directory
BE_PROJECTROOT (str): Absolute path to current project
BE_PROJECTSROOT (str): Absolute path to where projects are located
BE_ACTIVE (bool): In an active environment
```