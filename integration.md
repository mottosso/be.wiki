`be` applies a number of environment variables to the running process. In an existing system, you may prefer having the information stored in variables you already use.

<br>
<br>
<br>

### introduction

`be` thrives on collaboration. Not just amongst artists and developers, but between the often disparate tools part of any production pipeline. That's why you can "redirect" any of the environment variables it applies to better suit your workflow.

<br>
<br>
<br>

### how to redirect

In your `be.yaml`, enter any of `be`'s environment variables, followed by where you would like them to go.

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