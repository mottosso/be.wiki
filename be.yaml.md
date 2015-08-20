The per-project configuration of `be`.

```yaml
# custom environment variables
# Supports plain values, positional arguments
# and BE_-prefixed environment variables,
# as well as lists which is automatically
# concatenated into a OS-dependent string
# of paths
environment:
    MYVARIABLE: "My value"  # plain
    MYPROJECT: "{0}"  # positional
    PROJECTROOT: "{project}"  # BE_PROJECT
    CURRENTUSER: "{user}"  # BE_USER
    MYROOT: "$BE_PROJECTROOT"
    MYPATH: ["$PATH", "c:\some\other\path"]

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
