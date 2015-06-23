`be` allows your to define a project, and then share it with the world.

<br>
<br>
<br>

### introduction

A primary goal of `be` is to facilitate the sharing of project configurations and asset management tools.

Sharing your project definitions not only makes the world a better place, it also let's others test-drive your configuration. Picture a configuration used in thousands of projects. Picking such a configuration up, you can rest assured most of your production needs will have been accounted for and any quirks already ironed out.

A configuration can be bundled up into a "preset" and the shared. See [be-presets][1] for how to get started creating and sharing your presets.

**see also**


- [The farm](http://be.abstractfactory.io)
- [Creating and sharing presets][1]

[1]: https://github.com/mottosso/be-presets/wiki

<br>
<br>
<br>

### mechanism

When you type `be new` followed by a preset name, `be` will:

1. Look for a matching preset in its local repository, usually `~/.be/presets`
2. If a match is found, use it, else look remotely, usually in be-presets
3. If a match is found, download and use, else abort.

The default local repository directory can be overridden by setting the `BE_PRESETDIR` environment variable before calling the command.

- See [[environment]] for more details about available variables.