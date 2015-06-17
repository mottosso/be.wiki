```
Usage: be [OPTIONS] COMMAND [ARGS]...

  be - Minimal Asset Management System

  be initialises a context-sensitive environment for your project. Use "new"
  to start a new project, followed by "in" to enter it. A directory structure
  will have been setup for you in accordance with a project-specific file
  "templates.yaml" for any particular item you request, e.g. "peter".

  See help for each subcommand for more information and
  http://github.com/abstractfactory/be/wiki for documentation.

  Usage:
      # List available projects
      $ be ls
      - hulk
      # Start new project
      $ be new spiderman
      "spiderman" created.
      # Enter project
      $ be in spiderman/peter/model
      # Print environment
      $ be dump
      PROJECT=spiderman
      ITEM=peter
      TYPE=model

  Environment:
      BE_PROJECT (str): Name of current project
      BE_ITEM (str): Name of current item
      BE_TYPE (str): Family of current item
      BE_DEVELOPMENTDIR (str): Absolute path to current development directory
      BE_PROJECTROOT (str): Absolute path to current project
      BE_PROJECTSROOT (str): Absolute path to where projects are located
      BE_ACTIVE (bool): In an active environment

Options:
  --help  Show this message and exit.

Commands:
  ?       Print current context
  dump    Print current environment Usage: $ be dump...
  in      Set the current context to `context` Usage:...
  ls      List contents of current context Usage: $...
  new     Create new default preset Usage: $ be new...
  preset  Create, manipulate and query presets
  update  Update a local preset This command will cause...
  what    Print current context
```