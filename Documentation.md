# Documentation

This section outlines the usage of modules of this library.

## blurpo

Provide minimal, yet robust setup for Discord bot hosting.
~~But again, why you need a wrapper for a wrapper.~~

    import blurpo
    blurpo.load_ext('system') # Pre-load extension
    blurpo.run(TOKEN)

### `prefix(d: str) -> None`

Set bot prefix.

### `run() -> None`

[`discord.Client.run(os.environ['TOKEN'])`](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.run) equivalent, obviously.
### `load_ext(ext: str) -> None`

Loads [Discord.py extensions](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html#extensions) from relative path or installed packages. 

- `load_ext('foo.bar')` is roughly equivalent to [`load_extension('bar', package='foo')`](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Bot.load_extension).
- `load_ext('foo')` will import `blurpo.ext.foo` instead.

### `load_url(url: str) -> None`

Loads Discord.py extensions by url.
Downloaded extensions is located at `./exts/`.

### `load_env(fn: str = '.env') -> None`

Updates environment variables from relative path.