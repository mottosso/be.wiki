The per-project configuration of `be`.

```yaml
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

# Provide a series of commands to be run
# upon entering a project.
script:
- echo "Welcome to $BE_PROJECT, $BE_USER"

# Provide a series of Python statements
# to be run upon entering a project.
# Note: these commands are run *before* script
# and *before* entering the sub-shell.
python:
- print "Hello from Python!"
```
