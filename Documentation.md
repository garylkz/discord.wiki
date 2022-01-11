# Documentation

This section outlines the usage of modules of this library.

## blurpo

Provide minimal, yet robust setup for Discord bot hosting.
~~But again, why you need a wrapper for a wrapper.~~

`main.py`

    import blurpo
    blurpo.load_env()
    blurpo.load_local('blurpo.ext.code') # Loads built-in extensions
    blurpo.run()

`.env`

    TOKEN=[BOT TOKEN HERE]

### `prefix(d: str) -> None`

Set bot prefix.

### `run() -> None`

[`discord.Client.run(os.environ['TOKEN'])`](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.run) equivalent, obviously.

### `load_local(ext: str) -> None`

Loads [Discord.py extensions](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html#extensions) from relative path or installed packages. 

- `load_local('foo.bar')` is roughly equivalent to [`load_extension('.bar', package='foo')`](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Bot.load_extension).

### `load_remote(url: str) -> None`

Loads Discord.py extensions by url.
Downloaded extensions is located at `./mdl/`.

### `load_env(fn: str = '.env') -> None`

Updates environment variables from relative path.