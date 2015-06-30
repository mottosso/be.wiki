### read environment variables

These are the environment variables `be` reads upon starting up, all of which are optional.

```yaml
BE_PRESETSDIR: Optional absolute path to presets storage [1]
BE_GITHUB_USERNAME: Optional GitHub username [2]
BE_GITHUB_API_TOKEN: Optional GitHub token
```

- [1] Defaults to your home directory, .be/presets
- [2] See [[extended-preset-access|advanced#extended-preset-access]] for details

### written environment 

These are the environment variables `be` writes upon entering a project.

```yaml
BE_PROJECT: Name of current project, always the first positional argument
BE_DEVELOPMENTDIR: Absolute path to current development directory
BE_PROJECTROOT: Absolute path to current project
BE_PROJECTSROOT: Absolute path to where projects are located
BE_ACTIVE: In an active environment
BE_USER: Active[1] user
BE_SCRIPT: Path to script executed when entering a project
BE_PYTHON: Python command executed when entering a project
BE_ENTER: Whether or not the development directory was entered
BE_TEMPDIR: Path to current `be` temporary directory.
BE_ALIASDIR: Path to where `be` stores its aliases.
BE_ENVIRONMENT: Additional environment variables provided via be.yaml
```

- [1] can be overridden by using [[--as|in#--as]]

### access

Any environment variable prefixed `BE_` is accessible in templates and custom environment.

```yaml
asset: "{cwd}/{0}/{user}"
```

In this case, `user` is coming from `BE_USER`.

```yaml
environment:
  MYVARIABLE: "plain key"
  MYREFERENCE: "from BE_USER: {user}"
  MYTOPIC: "Topic argument {2}"
```

Any variables present prior to running `be`, prefixed with `BE_`, is also available here.

```bash
$ export BE_MYVARIABLE=myvalue
$ be ...
```