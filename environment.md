### read environment variables

These are the environment variables `be` reads upon starting up, all of which are optional.

```yaml
BE_PRESETSDIR: Optional absolute path to presets storage [1]
BE_GITHUB_USERNAME: Optional GitHub username [2]
BE_GITHUB_API_TOKEN: Optional GitHub token
```

- [1] Defaults to your home directory, .be/presets
- [2] GitHub credentials are required for fetching presets more often than 40/hour.

### written environment 

These are the environment variables `be` writes upon entering a project.

```yaml
BE_PROJECT (str): Name of current project
BE_ITEM (str): Name of current item
BE_TYPE (str): Family of current item
BE_DEVELOPMENTDIR (str): Absolute path to current development directory
BE_PROJECTROOT (str): Absolute path to current project
BE_PROJECTSROOT (str): Absolute path to where projects are located
BE_ACTIVE (bool): In an active environment
```
