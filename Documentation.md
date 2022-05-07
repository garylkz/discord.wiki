# Documentation

This section outlines the usage of modules of this library.

## nexity

Provide minimal, yet robust setup for Discord bot hosting.
~~But again, why you need a wrapper for a wrapper.~~

`main.py`

```py
import nexity

nexity.load_env()
nexity.load_local('nexity.ext.code') # Loads built-in extensions
nexity.run()
```

`.env`

```bash
TOKEN=[BOT TOKEN HERE]
```

### `prefix(d: str)`

Set bot prefix.

### `run(token: str = None)`

If `token` is `None`, it will uses `os.environ['TOKEN']` instead.

[`discord.Client.run(token)`](https://discordpy.readthedocs.io/en/stable/api.html#discord.Client.run) equivalent, obviously.

### `load_local(ext: str)`

Loads [Discord.py extensions](https://discordpy.readthedocs.io/en/stable/ext/commands/extensions.html#extensions) from relative path or installed packages. 

- `load_local('foo.bar')` is roughly equivalent to [`load_extension('.bar', package='foo')`](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html#discord.ext.commands.Bot.load_extension).

### `load_remote(url: str)`

Loads Discord.py extensions by url.
Downloaded extensions is located at `./mdl/`.

### `load_env(fn: str = '.env')`

Updates environment variables from relative path.