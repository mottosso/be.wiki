### be.yaml

```yaml
# be config

# be stores information in environment variables.
# Here you can remap to where this information goes.
redirect:
    BE_PROJECT: MYPROJECT
    BE_ITEM: MYITEM
    BE_TYPE: MYTYPE
    BE_PROJECTROOT: MYPROJECTROOT
    BE_PROJECTSROOT: MYPROJECTSROOT
    BE_DEVELOPMENTDIR: MYDEVELOPMENTDIR
    BE_SCRIPT: MYSCRIPT


# The build system is modeled after Travis-CI and consists
# of two primary steps; install and script. "install" is
# where you gather any required dependencies for your
# project, whereas "script" triggers the actual build.
before_install: # Not implemented
- echo "About to install.."

install: # Not implemented
- echo "Installing.."

before_script: # Not implemented
- echo "About to build.."

script:
- echo "Building.."

after_success: # Not implemented
- echo "Build succeeded!"

after_failure: # Not implemented
- echo "Build failed.."

after_script: # Not implemented
- echo "Build finished"
```

<br>
<br>
<br>

### environment variables

```yaml
BE_PROJECT (str): Name of current project
BE_ITEM (str): Name of current item
BE_TYPE (str): Family of current item
BE_DEVELOPMENTDIR (str): Absolute path to current development directory
BE_PROJECTROOT (str): Absolute path to current project
BE_PROJECTSROOT (str): Absolute path to where projects are located
BE_ACTIVE (bool): In an active environment
```

<br>
<br>
<br>

### extended preset access

By default, `be` provides access to presets up to 40 times per hour. If you need more access than that, you'll need to provide `be` with a [GitHub username and token](https://github.com/settings/tokens).

Once you have it, store it in your environment, for example.

```bash
$ export BE_GITHUB_USERAME=mottosso
$ export BE_GITHUB_API_TOKEN=0x4535061030xf0350gt03
```

`be` will now use this token for any requests it makes for presets.

<br>
<br>
<br>

### custom preset directory

`be` stores presets locally under `~/.be/presets`, but you can override this by storing an absolute path in the `BE_PRESETSDIR` environment variable.

```bash
$ export BE_PRESETSDIR=/server/be/presets
```

This way, presets can be shared amongst individual workstations across a network.