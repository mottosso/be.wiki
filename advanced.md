### extended preset access

By default, `be` provides access to presets [up to 60 times per hour][1]. If you need more access than that, you'll need to provide `be` with a [GitHub username and token][2].

Once you have it, store it in your environment, for example.

[1]: https://developer.github.com/v3/#rate-limiting
[2]: https://github.com/settings/tokens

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