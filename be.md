```
Usage: be [OPTIONS] COMMAND [ARGS]...

  be 0.2.0 - Minimal Directory and Environment Management System

  be initialises a context-sensitive environment for your project. Use "new"
  to start a new project, followed by "in" to enter it. A directory structure
  will have been setup for you in accordance with a project-specific file
  "templates.yaml" for any particular item you request, e.g. "peter".

  See help for each subcommand for more information and
  http://github.com/mottosso/be/wiki for documentation.

  Usage:
      $ be new ad --name spiderman
      "spiderman" created.
      $ be ls
      - spiderman
      $ be in spiderman shot1 animation
      $ be dump
      BE_PROJECT=spiderman
      BE_ITEM=peter
      BE_TASK=model

Options:
  -v, --verbose
  --help         Show this message and exit.

Commands:
  ?       Print current context
  dump    Print current environment Usage: $ be dump...
  in      Set the current topics to `topics` Usage: $...
  ls      List contents of current context Usage: $...
  mkdir   Create directory with template for topic of...
  new     Create new default preset Usage: $ be new...
  preset  Create, manipulate and query presets
  update  Update a local preset This command will cause...
```