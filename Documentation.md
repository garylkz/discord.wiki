# Documentation

This section outlines the usage of modules of this library.

## dscord

Provide minimal, yet robust setup for Discord bot hosting.
~~But again, why you need a wrapper for a wrapper.~~

    import dscord
    dscord.load('system') # Pre-load extension
    dscord.run(TOKEN)

### `dscord.load(name: str, package='dscord.ext': str) -> None`

Loads `discord.py` extensions from local libraries/modules. [`importlib.import_module(name, package)`](https://docs.python.org/3/library/importlib.html#importlib.import_module) equivalent, except that relative import are handled automatically (eg. `dscord.load('bar', 'foo')` imports `foo.bar`).

`name`, `package` - Name of module and package

### `dscord.run(token: str) -> None`

Obviously [`discord.Client.run()`](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.run) equivalent.

`token` - Discord bot's access token