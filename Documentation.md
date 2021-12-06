# Documentation

This section outlines the usage of modules of this library.

## blurpo

Provide minimal, yet robust setup for Discord bot hosting.
~~But again, why you need a wrapper for a wrapper.~~

    import blurpo
    blurpo.load('system') # Pre-load extension
    blurpo.run(TOKEN)

### `load(name: str, package='blurpo.ext': str) -> None`

Loads `discord.ext` based extensions from local libraries/modules. 

[`importlib.import_module(name, package)`](https://docs.python.org/3/library/importlib.html#importlib.import_module) equivalent, except that **relative import are handled automatically** (eg. `blurpo.load('bar', 'foo')` imports `foo.bar`).

### `run(token: str) -> None`

[`discord.Client.run()`](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.run) equivalent, obviously.