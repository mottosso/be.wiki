The per-project configuration of `be`.

```yaml
# be stores information in environment variables.
# Here you can remap to where this information goes.
redirect:
    BE_PROJECTROOT: MYPROJECTROOT
    BE_PROJECTSROOT: MYPROJECTSROOT
    BE_DEVELOPMENTDIR: MYDEVELOPMENTDIR
    BE_SCRIPT: MYSCRIPT

# custom environment variables
# Supports plain values, positional arguments
# and BE_-prefixed environment variables.
environment:
    MYVARIABLE: "My value"  # plain
    MYPROJECT: "{0}"  # positional
    PROJECTROOT: "{project}"  # BE_PROJECT
    CURRENTUSER: "{user}"  # BE_USER
    MYROOT: "$BE_PROJECTROOT"

# custom aliases on a per-project basis
alias:
    app: "notepad"
    maya: "/opt/var/autodesk/maya2015/bin/maya.exe"
    photoshop: "c:\program files\adobe\photoshop\photoshop.exe"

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
- >
    def greeting():
        import getpass
        return "Hello %s" % getpass.getuser().title()
    print greeting()
```
