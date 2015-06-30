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
BE_PROJECT: First topic, i.e. {0}
BE_PROJECTROOT: Absolute path to current project
BE_PROJECTSROOT: Absolute path to where projects are located
BE_BINDING: Binding between template and item in inventory
BE_DEVELOPMENTDIR: Absolute path to current development directory
BE_CWD: Current `be` working directory
BE_TOPICS: Arguments to `in`
BE_ACTIVE: 0 or 1, indicates an active be environment
BE_USER: Current user, overridden with `--as`
BE_SCRIPT: User-supplied shell script
BE_PYTHON: User-supplied python script
BE_ENTER: 0 or 1 depending on whether the topic was entered
BE_GITHUB_API_TOKEN: Optional GitHub API token
BE_ENVIRONMENT: Space-separated list of user-added environment variables
BE_TEMPDIR: Directory in which temporary files are stored
BE_PRESETSDIR: Directory in which presets are searched
BE_ALIASDIR: Directory in which aliases are written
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