In this document you'll find information on how to integrate `be` in your current production.

<br>
<br>
<br>

### introduction

`be` thrives on collaboration. Not just amongst artists and developers, but between the often disparate tools part of any production pipeline. `be` provides several mechanisms for it to interact with your surrounding system.

- script
- alias
- redirect

<br>
<br>
<br>

### script

Scripts allow developers to trigger arbitrary commands, both shell and Python upon an artist entering a project.

<br>
<br>
<br>

### alias

Aliases enables developers with the ability to provide their artists with shortcuts to executables relevant to the current project.

<br>
<br>
<br>

### redirect

`be` applies a number of environment variables to a command-line session upon an artist entering a project. You can override their default names via the `redirect` portion of the configuration file.

In your [[`be.yaml`|reference#be.yaml]], enter any of `be`'s environment variables, followed by where you would like them to go.

```yaml
redirect:
    BE_PROJECT: MY_PROJECT_VARIABLE
    BE_DEVELOPMENTDIR: MY_CURRENT_DIR
```

The next time you enter this project, your custom environment variables will be filled in with data from the source variables.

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