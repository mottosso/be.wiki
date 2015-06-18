In this document you'll find information on how to integrate `be` in your current production.

<br>
<br>
<br>

### introduction

`be` thrives on collaboration. Not just amongst artists and developers, but between the often disparate tools part of any production pipeline. `be` provides three distinct mechanisms for it to interact with your surrounding system.

- script
- alias
- redirect

<br>
<br>
<br>

### script

Scripts allow developers to trigger arbitrary commands upon an artist entering a project.

```bash
$ be in hulk/shot01/animation
Welcome to shot01, marcus
```

<br>
<br>
<br>

### alias

Aliases enables developers to provide artists with shortcuts to executables relevant to the current project.

```bash
$ be in evasive_cactus/hero/model
$ app
Launching designated application for "evasive cactus"..
```

There are two ways in which you can work with aliases.

- outside in
- inside out

#### outside in

The simplest way is to hard-code an alias to a specific executable in your local workstation.

```yaml
alias:
    maya: "c:/program files/autodesk/maya2016/bin/maya.exe"
```

This approach works well for well insulated and single-platform environments in which you have full control over where software gets installed.

#### inside out

A cross-platform and more resilient alternative is to provide aliases to scripts that are then responsible for launching the appropriate version for the current platform.

```yaml
alias:
    maya: maya2016
```

In this case, your system is assumed to have access to a file called `maya2016` somewhere on the current `PATH`. This file, let's call it script, is then responsible for looking up your platform, your environment and user to determine which exact software to launch and where to find it.

On a Linux workstation, the following may be the contents of `maya2016` available on the `PATH`.

```bash
/programs/maya2016/bin/maya
```

Similarly, within the same production but on a separate workstation, this time on Windows, another script may be available on the `PATH` looking like this.

```bat
start "" "c:\program files\autodesk\maya2016\bin\maya.exe"
```

From the perspective of `be`, the developer and the artist launching Maya, it doesn't matter which is the current platform.

<br>
<br>
<br>

### redirect

`be` applies a number of environment variables to a command-line session upon an artist entering a project. You can override their default names via the `redirect` portion of the configuration file.

In your [[be.yaml]], enter any of `be`'s environment variables, followed by where you would like them to go.

```yaml
redirect:
    BE_PROJECT: MY_PROJECT_VARIABLE
    BE_DEVELOPMENTDIR: MY_CURRENT_DIR
```

The next time you enter this project, your custom environment variables will be filled in with data from the source variables.

- See [full list][1] of available variables.

[1]: https://github.com/mottosso/be/wiki/environment#written-environment

<br>
<br>
<br>

### available variables

Here are all the variables you may choose to redirect.

```yaml
BE_PROJECT (str): Name of current project
BE_ITEM (str): Name of current item
BE_TYPE (str): Family of current item
BE_DEVELOPMENTDIR (str): Absolute path to current development directory
BE_PROJECTROOT (str): Absolute path to current project
BE_PROJECTSROOT (str): Absolute path to where projects are located
BE_ACTIVE (bool): In an active environment
```